# Troubleshooting Guide

| Symptom | Check |
| --- | --- |
| PostgreSQL connection rejected | Confirm actual host, port, DB name and login. Check PostgreSQL client permissions, TLS CA, hostname and route to the database. |
| DB reachable but setup blocks | Check schema history. Fresh installation expects an empty database. An existing customer database needs the compatible runtime or reviewed adoption and migration. |
| Init or writer floor fails | Preserve the keyring, runtime config, sealed plans and last verification receipt. Verify the exact material and approved plan. Do not generate replacement keys for an existing database. |
| Browser opens but API requests fail | Verify Web, API and Scheduler endpoints on loopback. Check the browser origin in private configuration and corresponding endpoint values in the public configuration. |
| Port unavailable on Windows | Confirm the owner using `Get-NetTCPConnection` and choose free ports for new installs. Avoid stopping application services owned by another installation. |
| Native service does not start | Check Services, Event Viewer, `%ProgramData%\Pragmeter\setup.log`, and the protected per-service log directories. Verify service SID access to its directory and required config. |
| Docker container does not reach health | Use Compose `ps` and view the local logs for the scoped service. Confirm the image digest, named volumes, exact config bindings and completed init state. |
| Setup or upgrade was interrupted | Preserve logs, previous release and setup checkpoints. For an incomplete database bootstrap or schema change, follow the guarded recovery workflow before starting any services. |

Share only sanitized evidence with support. Report the edition, release manifest identity, event timestamps, failed health path or command exit status, and which checks already passed. Keep configurations, private log entries, databases, plans, keys and secrets in their authorized locations.
