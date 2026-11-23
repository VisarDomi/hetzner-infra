# veron3 Hetzner

Read [deploy/README.md](deploy/README.md) and the private environment topology and credentials docs before a deploy.
Check each project's publisher before pushing or deploying: `main` pushes trigger its configured watcher, webhook, or dedicated CI.

Returned production projects must serve, authenticate, store data, run workers, and take local backups without the build workstation.
Off-server backup fetches may remain.
Restore current authoritative state, never frozen migration copies.
Preserve functionality and unrelated data; do not run blanket service or authentication resets.
Required recovery must survive reboot without an agent or helper.

"Move this, then circle back" preserves and resumes the unfinished repair.
Delegated work must state the exact project and destination, topology and data owner, deployment authority, resource and device limits, validation, and delivery criteria; do not pass inherited history.
