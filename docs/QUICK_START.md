# Pragmeter Quick Start

Choose **Docker Edition** for Linux with Docker Compose or **Windows Edition** for native Windows services. Both need PostgreSQL, a valid Pragmeter license, and an administrator to finish browser setup.

1. Verify the SHA-256 checksum of the supplied package against the release checksum list. On Linux use `sha256sum -c SHA256SUMS` from the distribution directory. On Windows use `Get-FileHash .\PragmeterSetup.exe -Algorithm SHA256` and compare the result for that path.
2. For Docker, unpack the Docker archive and follow the managed or external database steps in the [Installation Guide](INSTALLATION_GUIDE.md). For Windows, run `PragmeterSetup.exe` as an administrator and enter the database and local port settings.
3. Open the dashboard on the installation host. Both editions default to `http://127.0.0.1:3001`.
4. Follow the first-run browser prompts to activate your license and establish the first administrator. Keep the installation on loopback or behind restricted access during setup.
5. Run the provided health checks and create a recoverable database, document and key backup before onboarding users.

Existing customers should start with the [Upgrade Guide](UPGRADE_GUIDE.md).
