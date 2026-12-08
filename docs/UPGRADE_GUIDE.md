# Upgrade and Rollback Guide

Read the current release manifest and keep the last verified compatible runtime package. Schedule downtime and verify a restorable backup of the database, documents, runtime configuration, keyring, licensing and recovery files. Preserve the installation's original service and database identities.

## Runtime upgrade or repair

- **Docker.** Leave PostgreSQL and all persistent volumes in place. Stage the candidate release separately with the same project and protected paths. Use `scripts/manage-installation-docker.py switch-runtime` with the candidate package, exact current API and worker IDs through `--writers`, and `--confirm-external-writers-stopped` after checking all writers and controllers. Pass `--confirm-independent-backup` after verifying the recovery copy. It validates the existing schema, stops application services and replaces only the application containers. Use `health` and verify authenticated application workflows. To roll back a failed runtime-only update, repeat with the previous verified compatible package and the exact currently registered writer IDs.
- **Windows.** Re-run Setup, select the existing Program Files installation directory and confirm the recovery backup. Setup checks compatibility with the current schema, installs into a separate release directory, and preserves data and configuration. It restores the prior compatible runtime on a failed cutover. To select the retained release, invoke `Manage-Pragmeter.ps1 -Action Rollback -InstallRoot '<original directory>'` from an elevated 64-bit PowerShell session.

## Schema, credential changes and legacy adoption

Runtime repair, upgrade and rollback are available only when the installed schema matches the candidate. A pending migration or legacy schema needs the guarded Pragmeter schema workflow and an independently restorable backup. The migration engine checks ordered history and manifest checksums. Follow the installation's published compatibility rules and confirm the exact PostgreSQL target. There is no implicit downgrade. Recovery may require restoring PostgreSQL and the corresponding encrypted installation files as a set.

A protocol3 transition from legacy credentials also needs the preserved original key and SMTP material, backup restore verification, zero writers and explicit approval of the sealed plan SHA. Use the reviewed edition-specific bootstrap workflow and retain the writer floor. Do not copy plan approvals across installations, lower the floor, or start incompatible executables against the upgraded database. Existing Windows services that were installed by a different mechanism require an administrator-managed adoption. The wizard refuses to assume ownership of them.
