# System Requirements

Use x86-64 hosts. Size CPU, memory, IOPS and backup storage against the expected peak workload, document retention, and integration throughput. For initial sizing of a small installation, reserve 4 vCPUs, 8 GiB RAM and 50 GiB free SSD space when PostgreSQL is external. With dedicated PostgreSQL on the same host, start with 8 vCPUs, 16 GiB RAM and 100 GiB free SSD space. These are planning estimates, not measured capacity. Reserve separate storage for backups and WAL retention.

| Requirement | Docker Edition | Windows Edition |
| --- | --- | --- |
| Host | Linux x86-64 with local Docker Engine and Compose v2 | Windows Server 2019 or later, Desktop Experience, x64 Windows PowerShell 5.1 and administrator elevation |
| Package operator | Python 3.11 or later with local Docker and filesystem authority | Native services use LocalService and per-service filesystem grants |
| Database | PostgreSQL 16 dedicated container or an external PostgreSQL 16 server | Reachable PostgreSQL 16 installation provisioned separately |
| Ports | Web 3001, API 8000, worker 8008, PostgreSQL 5432 inside the private network | Web 3001, API 8000 and worker 8008 on loopback, PostgreSQL target configurable |
| Database backup tools | PostgreSQL 16 clients for external backup and restore, provided by the DB container in managed mode | PostgreSQL 16 client tools installed separately for database backups |

Use a database login scoped to the installation database. Schema migration requires ownership of the application objects and sufficient privileges for the reviewed migrations. External DB traffic uses `verify-full` TLS, a trusted CA and a host matching the certificate. Export no database or internal service port directly to the internet. Place remote browser access behind an HTTPS reverse proxy and align the allowed origin and public routing configuration.

Allow the licensed outbound HTTPS path and the integrations you explicitly configure. Optional integrations can have additional requirements. Docker Hub is needed to retrieve the pinned image references unless those images have been staged locally.
