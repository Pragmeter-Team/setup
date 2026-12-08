# Installation Guide

Pragmeter uses a Go API gateway, a background scheduler and an embedded browser application. PostgreSQL stores the application records. Keep the document store, keyring, recovery files and database on persistent storage. The platform creates its first administrator through the browser setup flow.

## Docker Edition

1. Verify the versioned archive and unpack it to a new release directory on the installation host. Use a local Docker daemon. Load the packaged offline initialization image with `docker load -i images/pragmeter-init.tar`. Pull the exact API, scheduler and web image references in `installation.env.example`. For a managed database, pull the PostgreSQL digest listed in `compose.managed-db.yml`.
2. Choose a unique project, network and persistent volume names. Create the private network with `docker network create <network-name>`. Use the same names in every operation. Use new names for a fresh installation. The setup operator claims only reviewed project volumes.
3. Copy the environment, private configuration and public configuration templates into an operator-owned installation directory outside the release. Set the environment values to **absolute paths**. Install the private configuration and input directory with owner UID 65532 and mode `0600`/`0700`, respectively. Create a root-owned mode `0700` directory for `PRAGMETER_REGISTRY_CONFIG`, the private runtime mirror. Keep `installation.env` and its deployment lock in root/operator-protected paths. Set matching project and database identifiers in both the environment and private JSON.
4. Stage the database password and exact default SMTP password as files in the protected input directory with UID 65532 and mode `0600`. Use an approved secret store as the source. Never paste passwords into Compose, the environment file, command lines or logs.
5. For **managed PostgreSQL**, keep `db` as the hostname and include `--managed-fresh-database`. Provision a distinct administrative password at `PRAGMETER_DB_ADMIN_PASSWORD_FILE` (root-owned `0600`). Copy the exact application password to `PRAGMETER_DB_PASSWORD_FILE` with owner UID 999 and mode `0600`. The bootstrap still reads its independent UID 65532 copy. The dedicated PostgreSQL image creates the database owner without superuser rights. For **external PostgreSQL**, create an empty application database, enter its real host/name/user and port, and omit the managed flag. Set `PRAGMETER_DB_CA_FILE` to the reviewed public CA file and set `db_sslmode` to `verify-full` and `db_sslrootcert` to `/installation/ca/postgres.pem` in the private JSON. The operator adds the TLS override and mounts the CA read-only. Set the private `api_url` to the browser's exact origin (`http://127.0.0.1:3001` with defaults).
6. Run from the unpacked package directory using the local administrative account. Substitute your exact values and include the relevant flags in `common`.

```bash
common=(--env-file /srv/pragmeter/installation.env
  --lock-file /srv/pragmeter/operation.lock
  --expect-host db --expect-port 5432 --expect-database PrgDB --expect-user prgadmin
  --managed-fresh-database --registry-runtime --web)
python3 scripts/initialize-installation-linux.py prepare "${common[@]}"
python3 scripts/initialize-installation-linux.py bootstrap "${common[@]}" --confirm-external-writers-stopped
python3 scripts/initialize-installation-linux.py verify "${common[@]}"
python3 scripts/manage-installation-docker.py health "${common[@]}"
```

Open the web UI locally and follow the [Quick Start](QUICK_START.md) to finish application setup. The DB never receives a host port binding from the managed overlay.

## Windows Edition

1. Review the [System Requirements](SYSTEM_REQUIREMENTS.md) and provision an empty database. Have the database owner login, password, exact default SMTP password and external database CA PEM available.
2. Verify and run `PragmeterSetup.exe` under an administrator account. Select a directory within 64-bit Program Files, then enter the PostgreSQL settings and three distinct free local ports. The wizard validates the connection and empty schema before bootstrap.
3. Setup installs `PragmeterApiGateway`, `PragmeterScheduler` and `PragmeterWebUi` as Windows services and verifies their local HTTP endpoints. Runtime configuration, logs, documents and key material live under `%ProgramData%\Pragmeter`. The services run as LocalService with distinct Windows service SIDs. Keep service binaries read-only to the service identities.
4. Open the browser locally, complete license and administrator setup, then take your first backup. For use from other hosts, configure a restricted HTTPS reverse proxy and the matching browser and API configuration. The installer leaves firewall changes to the site administrator.

For repair, run the matching verified installer in the original application directory. For removal, select **Pragmeter** in Windows Apps or use its uninstaller. Uninstall preserves PostgreSQL, configuration, documents, keys and logs for recovery.
