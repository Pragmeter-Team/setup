# Configuration Reference

| Setting | Meaning |
| --- | --- |
| `PRAGMETER_INSTALLATION`, `PRAGMETER_NETWORK` | Unique Docker Compose project and its isolated application network. |
| `PRAGMETER_DB_VOLUME`, `PRAGMETER_DOCUMENT_VOLUME` | Explicit persistent volume names. The database volume is only used by managed PostgreSQL. |
| `PRAGMETER_CONFIG`, `PRAGMETER_INPUT_DIRECTORY` | Protected bootstrap JSON and temporary secret input directory. Only the init step mounts the input directory. |
| `PRAGMETER_DB_ADMIN_PASSWORD_FILE`, `PRAGMETER_DB_PASSWORD_FILE` | Managed PostgreSQL administrator secret and its UID 999 copy of the application secret. |
| `PRAGMETER_DB_CA_FILE` | Reviewed host CA PEM path mounted read-only for a TLS-enabled external database. |
| `PRAGMETER_REGISTRY_CONFIG` | Absolute private runtime mirror path used by the registry runtime overlay. The installer writes it only after successful bootstrap. |
| `PRAGMETER_LISTEN_HOST` | Host address for Docker port bindings. Default `127.0.0.1`. |
| `db_host`, `db_port`, `db_name`, `db_user` | Exact authorized DB identity, matched against the operator arguments. |
| `db_sslmode`, `db_sslrootcert` | TLS mode and trusted CA path as seen by the application. Use `verify-full` for external PostgreSQL. |
| `api_url` in private JSON | Allowed public **browser origin**, including nonstandard port. No path, wildcard or embedded authentication. |
| `api_url`, `api_port`, `scheduler_port` in public JSON | API and Scheduler endpoint routing used by the browser. Serve a public-only file. |
| `encryption_keyring_file`, `default_smtp_password_file` | Protected installation keyring and encrypted SMTP material. Retain the same files through maintenance. |
| `installation_bootstrap` | Target identity, mode and protected input/output locations. Fresh IP/hostname/name changes after bootstrap require reviewed recovery. |
| `credential_startup_migration` | Existing plan/floor options. Disabled by default. Enable only in the exact approved credential-migration workflow. |
| `document_storage_directory` | Persistent document store. Back up with PostgreSQL and preserve ownership. |

Docker Compose settings contain identifiers and paths. Keep plaintext input files in protected directories with restricted ownership. Keep private runtime JSON, keyring, encryption receipts and backups access-controlled. Provide certificates without bundling private keys.

On Windows, the runtime JSON and public JSON are separate under `Runtime` and `Public`. The install wizard configures service ports, stores the PostgreSQL password in the encrypted runtime config and removes temporary input copies when the run finishes. Keep the original credentials available through the approved secret store. Configuration changes require controlled restart and endpoint verification.
