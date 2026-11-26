# veron3 auto-deploy

Push to `main` on any configured project → detected within ~1 minute, then built and deployed. Check each project's publisher before pushing: `main` pushes trigger its configured watcher, webhook, or dedicated CI.

## Local configuration

Before running any deploy script, copy the example config and fill in your local workspace and server target:

```bash
cp deploy/deploy.conf.example deploy/deploy.conf
```

`deploy/deploy.conf` is gitignored and read by `deploy.sh`, `status.sh`, and `check-subdomains.sh` (`WORKSPACE`, `SERVER`, `SERVER_HOME`, `HUGO_BIN`).

Visar's local PC (z440) is the build server. `veron3-deploy.service` checks remote `main` SHAs every 60s with one batched GitHub GraphQL request for all unique repositories. It uses the existing `gh auth` login in memory, reuses HTTPS connections where possible, and blocks between checks. Unchanged projects run no Git fetches, builds, SSH deployment commands, or working-tree scans. If the API/login is unavailable, it falls back to `git ls-remote` once per unique repo and retries the API next cycle.

Only projects with a remote SHA different from `deploy/.state/<project>.sha` invoke `deploy.sh`. That script fetches and builds from `origin/main` via `git archive` (never touches the working tree), and deploys via rsync or the existing local deploy adapter. Failed or busy deployments stay pending and retry on the next check; deleting a state file still forces a redeploy. The subdomain audit runs after an actual admin deployment, rather than on unchanged checks. GitHub push webhooks are the immediate path: the server queues each push, and `veron3-webhook-drain.service` on the PC claims it and runs the same `deploy.sh`. That receiver and queue live with the server configuration in a private repository; this watcher is the catch-up path for anything they miss.

## Quick reference

```bash
./deploy/status.sh                                    # what's deployed
journalctl --user -u veron3-deploy.service -f         # live logs
systemctl --user restart veron3-deploy.service        # restart watcher
journalctl --user -u veron3-webhook-drain.service -f  # webhook queue logs
./deploy/deploy.sh <project>                          # manual deploy
```

## Adding a new project

Five steps. Takes ~5 minutes.

### Step 1: Add config to deploy.sh

Open `deploy/deploy.sh` and add one entry to each config array in the `PROJECT CONFIGURATION` section:

```bash
# Example: adding a new project called "myapp"

declare -A REPO_DIRS=(
    ...existing...
    [myapp]="my-app-repo"            # directory name under $WORKSPACE
)

declare -A SERVER_PATHS=(
    ...existing...
    [myapp]="${SERVER_HOME}/myapp"   # where files go on the server
)

declare -A DEPLOY_TYPES=(
    ...existing...
    [myapp]="static"                 # "static", "node" or "python"
)

declare -A INSTALL_CMDS=(
    ...existing...
    [myapp]="npm ci"                 # install command ("true" if nothing to install)
)

declare -A BUILD_CMDS=(
    ...existing...
    [myapp]="npm ci && npm run build"  # build command (runs in extracted source dir)
)

declare -A BUILD_OUTPUTS=(
    ...existing...
    [myapp]="dist"                   # where build output lives (relative to project root)
)

declare -A SERVICE_NAMES=(
    ...existing...
    [myapp]=""                       # systemd service name (only for "node" type, empty for static)
)

declare -A ENV_FILES=(
    ...existing...
    [myapp]=""                       # .env file needed at build time (empty if not needed)
)
```

**Deploy types:**
- `static` — rsync build output to server path. No restart needed. (SPAs, Astro, static sites)
- `node` — rsync build output + package.json, run `npm ci --production` on server, restart systemd service. (SvelteKit, Express, etc.)
- `python` — rsync the source, keep the server's existing `venv`, restart the systemd service.

### Step 2: Add to watcher

Open `deploy/watcher.sh` and add the project name to the `PROJECTS` array:

```bash
PROJECTS=(...existing... myapp)
```

### Step 3: Ensure server directory exists

```bash
ssh <server-user>@<server> "mkdir -p ~/<project>"
```

For Node apps, you also need a systemd service on the server:

```bash
ssh <server-user>@<server> "sudo tee /etc/systemd/system/myapp.service" << 'EOF'
[Unit]
Description=myapp
After=network.target

[Service]
Type=simple
User=<server-user>
WorkingDirectory=/home/<server-user>/myapp
ExecStart=/usr/bin/node build
Restart=on-failure
RestartSec=5
EnvironmentFile=/home/<server-user>/myapp/.env

[Install]
WantedBy=multi-user.target
EOF

ssh <server-user>@<server> "sudo systemctl daemon-reload && sudo systemctl enable myapp"
```

For static sites, add a Caddy block in `/etc/caddy/Caddyfile`:

```
myapp.veron3.space {
    root * /home/<server-user>/myapp
    file_server
    try_files {path} /index.html
}
```

Then `ssh <server-user>@<server> "sudo systemctl reload caddy"`.

### Step 4: Restart watcher

```bash
systemctl --user restart veron3-deploy.service
```

The watcher will immediately detect the new project has no deployed SHA and deploy it.

### Step 5: Verify

```bash
./deploy/status.sh
```

## Repos outside the workspace

Some projects live outside the deploy workspace (`$WORKSPACE`). These need symlinks so the deploy script can find them. After cloning on a fresh machine, recreate these:

```bash
ln -s ~/work/trading/trader "$WORKSPACE/trader-ui"
ln -s ~/work/trading/position-opener "$WORKSPACE/position-opener"
```

If a project's `REPO_DIRS` entry points to a directory that doesn't exist directly under the workspace, check whether it lives in another repo directory (e.g. `trading-repos/`, `manga-repos/`) and create a symlink.

## How it works

```
 You push to main
       │
       ▼
 GitHub (origin/main)
       │
       │  one batched remote-head check (every 60s)
       ▼
 SHA changed? ──no──▶ skip
       │
      yes
       │
       ▼
 git fetch origin main, then git archive origin/main
       │
       ▼
 /tmp/veron3-build/<project>/
       │
       ▼
 npm ci && npm run build
       │
   build ok? ──no──▶ log error, server keeps running old version
       │
      yes
       │
       ▼
 rsync to <server-user>@<server>:~/<project>/
       │
       ▼
 (node only) npm ci --production && systemctl restart <service>
       │
       ▼
 Save SHA to deploy/.state/<project>.sha
```

## Troubleshooting

**Build fails**: Check `deploy/logs/<project>.log` for the full build output.

**Service won't restart**: SSH to server and check `journalctl -u <service> -n 50`.

**Watcher not running**: `systemctl --user status veron3-deploy.service`. If dead, check `journalctl --user -u veron3-deploy.service -n 100`.

**Git head fallback warning**: Check `gh auth status` for the service user. Git fallback preserves detection when API access is missing, but uses more CPU/network than the normal batched path. API reconnects, partial access failures, and refreshed login tokens are retried automatically. A successful normal cycle logs `Head check: N/N repos, 0 pending, 0 deployed` without a fallback warning.

**Force redeploy**: Delete the state file and restart: `rm deploy/.state/<project>.sha && systemctl --user restart veron3-deploy.service`

**PC rebooted**: The service auto-starts (linger enabled). It catches up on all missed deploys on the first cycle.

**Watcher regression checks**: `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s deploy/tests -v`. These use temporary Git remotes and fake deployment handlers; they never deploy to real services.
