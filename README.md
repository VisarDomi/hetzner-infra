# hetzner-infra

The deploy tooling and admin pages for my self-hosted setup. A Hetzner server is the public edge
and runs most of my sites. My home PC builds the deploys and runs the heavier apps (the trading
system), reached through a reverse SSH tunnel. About 20 projects deploy through this repo: a push
to a project's `main` goes live with no manual step.

```
browser ─▶ Hetzner: Caddy (automatic HTTPS) + Authelia (single sign-on)
             ├─▶ apps on the server
             └─▶ autossh reverse tunnel ─▶ gateway on the home PC ─▶ apps on the PC

git push ─▶ GitHub ─▶ webhook ─▶ queue on the server ─▶ PC claims it ─▶ deploy.sh
                                                      (the server builds it if the PC is off)
             └──────── watcher.py, every 60 s: catches anything the webhook missed
```

The server side (Caddy, Authelia, the tunnel, the webhook queue, backups) lives in a private
repository because it holds addresses and secrets. This repo is the part that is safe to share.

## Deploys (`deploy/`)

- **[`deploy.sh`](deploy/deploy.sh)**: one config table for every project. It builds from
  `origin/main` with `git archive`, so a dirty working tree never ships. It reuses `node_modules`
  while the lockfile hash is unchanged and takes a lock per project, so two deploys of one project
  never overlap. A failed build never publishes, so the old version keeps running.
- **[`watcher.py`](deploy/watcher.py)**: every 60 seconds it reads the `main` head of every
  repository in one batched GitHub GraphQL request. A project with no new commit costs no fetch,
  no build and no SSH command. If the API fails, it falls back to `git ls-remote` for that cycle.
  It never deploys from a missing result, and a failed or busy deploy stays pending for the next
  cycle.
- **[`dashboard/index.html`](deploy/dashboard/index.html)**: the build history page, one line per
  build from either machine.
- **[`check-subdomains.sh`](deploy/check-subdomains.sh)**: after an admin deploy, warns when the
  server routes a subdomain that the admin portal does not list.

How to add a project and fix a failed deploy: [deploy/README.md](deploy/README.md).

## Measured

- **Idle CPU of the watcher: 3.96% → 0.016% of one core.** The old watcher ran the deploy script
  for all 20 projects every minute, with a Git fetch over SSH each time. Measured with the
  service's cgroup CPU counter over two 120-second windows before and after, with no real deploys
  in either: [report](deploy/reports/2026-10-21-watcher-cpu.json),
  [raw samples](deploy/reports/2026-10-21-watcher-cpu-samples.json).
- **11 regression tests** for the watcher. They use temporary Git remotes and fake deploy
  handlers, so they never touch a real service: [tests](deploy/tests/test_watcher.py),
  [last recorded run](deploy/reports/2026-10-21-watcher-tests.txt).

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s deploy/tests -v
```

## Also here

- **[`projects-portal/`](projects-portal)**: the admin page behind single sign-on that lists the
  hosted services (SvelteKit, static build). Some of them are friends' apps that I host.
- **[`pm-graph/`](pm-graph)**: a dependency graph of project tickets. The ticket tracker it reads
  is retired, so this app is no longer built or served. The source stays for reference.
