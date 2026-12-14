# GT Edge AI Server: downloads

Release downloads for **GT Edge AI Server** (Gen 4), the private AI gateway, model catalog and admin console from GT Edge AI. This repository holds downloads and install steps only. It contains no source code.

- Includes 5 free commercial use licenses.
- No support included. For support or more licenses, contact sales: https://gtedge.ai

Get the files from the [Releases page](https://github.com/GT-Edge-AI/gtedge-server/releases). More: https://gtedge.ai/server

## Current release: 1.0.7 (Dec 14, 2026)

Packages are unsigned. Check each download against SHA256SUMS before you install it.

| For | File |
|---|---|
| Ubuntu Server 24.04 or 22.04, x86-64 (install bundle) | gtedge-server-1.0.7-linux-amd64.tar.gz |
| Ubuntu Server 24.04 and 26.04 LTS, x86-64 (.deb) | gtedge-server_1.0.7_amd64.deb |
| RHEL 8, Rocky Linux 8, AlmaLinux 8 (x86-64, external PostgreSQL 16 + pgvector) | gtedge-server-1.0.7-1.el8.x86_64.rpm |
| RHEL 9.4 or later, Rocky Linux 9, AlmaLinux 9 (x86-64) | gtedge-server-1.0.7-1.el9.x86_64.rpm |
| RHEL 10, Rocky Linux 10, AlmaLinux 10 (x86-64) | gtedge-server-1.0.7-1.el10.x86_64.rpm |
| SUSE Linux Enterprise Server 15 SP6 or newer (x86-64) | gtedge-server-1.0.7-1.sles.x86_64.rpm |
| NVIDIA® DGX Spark (DGX OS 7), Ubuntu Server 24.04 or 22.04, ARM64 | gtedge-server-1.0.7-linux-arm64.tar.gz |
| RHEL 9.4 or later, Rocky Linux 9, AlmaLinux 9 (ARM64 / aarch64) | gtedge-server-1.0.7-1.el9.aarch64.rpm |
| RHEL 10, Rocky Linux 10, AlmaLinux 10 (ARM64 / aarch64) | gtedge-server-1.0.7-1.el10.aarch64.rpm |


New in 1.0.7: **Software updates from the console.** Admins open Server administration > Updates to check for a new release and install it with Update now: the file is checked against SHA256SUMS, the database is backed up, the server restarts, and a failed update is rolled back with the cause shown. Download only and Upload package (for servers without internet access) are there too. Everything in 1.0.6 (Model Router in the main menu, Shadow AI Sensor) and earlier is included. See the [release notes](https://github.com/GT-Edge-AI/gtedge-server/releases/tag/v1.0.7).

macOS: the 1.0.7 macOS files are not on this release yet. Until they are added, use the macOS files from the [1.0.6 release](https://github.com/GT-Edge-AI/gtedge-server/releases/tag/v1.0.6).

Check a download:

    sha256sum -c SHA256SUMS --ignore-missing          # Linux
    shasum -a 256 -c SHA256SUMS-macos.txt             # macOS

## Every API on one address

Set the server's DNS name (FQDN) at install time with `--fqdn`. Every API is then served on `https://<fqdn>/`, on one host and port: the AI API (OpenAI and Anthropic compatible, `https://<fqdn>/api/tenant/v1` or `https://<fqdn>/v1`), Desktop enrollment and sync, sign-in, single sign-on and the admin API. Apps can read `https://<fqdn>/.well-known/gtedge-server` to find them. The full list is in ENDPOINTS.md inside each package. Admins can change the address later in the console: Settings, Server address.

## Install on Ubuntu Server 24.04 or 22.04

x86-64 is shown. On NVIDIA DGX Spark (DGX OS 7) or another ARM64 machine, use the `linux-arm64` file and folder instead.

```bash
sha256sum -c SHA256SUMS --ignore-missing
tar xzf gtedge-server-1.0.6-linux-amd64.tar.gz
cd gtedge-server-1.0.6-linux-amd64
sudo scripts/install-single-node.sh --fqdn ai.example.com --admin-email you@example.com --images-dir ./images
```

The installer creates the console sign-in for `--admin-email`. Its temporary password is in /var/lib/gtedge-server/console-temp-password.txt (root only). You choose a new password at first sign-in. Options: `--cors-origin` for browser apps on other origins, `--acme-issuer` for a cert-manager issuer such as Let's Encrypt.

The bundle contains the installer, the Helm chart, the two container images (server and gateway) and the install guide (`docs/INSTALL_SINGLE_NODE.md`). Internet access is not needed after the download, except for the k3s and Helm binaries on a fresh host (see the guide for the air-gapped steps).

## Install on RHEL, Rocky Linux and AlmaLinux

### Requirements

- x86_64 or aarch64 (ARM64) server or VM. On x86_64 RHEL 9 VMs, use CPU type "host" so AVX2 is available.
- Node.js 22, PostgreSQL 16 with pgvector, and Valkey or Redis. These come from the standard RHEL AppStream repositories. Nothing comes from EPEL.
- The server runs no AI models itself. It connects to your separate inference hosts.

### Install

RHEL 9 only, first enable the module streams:

    sudo dnf module enable -y nodejs:22 postgresql:16

RHEL 9 and RHEL 10:

    sudo dnf install ./gtedge-server-1.0.6-1.el9.x86_64.rpm     # .el10 file on RHEL 10, .aarch64 files on ARM64
    sudo gtedge-server-setup --fqdn <your server name> --admin-email <your email>

Then open https://<your server name>:8443 in a browser and sign in as `--admin-email` with the temporary password from `sudo cat /var/lib/gtedge-server/console-initial-password`. You choose a new password at first sign-in. Give your users the CA certificate from /etc/gtedge-server/tls/ca.crt, or use `--acme <email>` for a Let's Encrypt certificate.

The setup is safe to run again. Running it with a new `--fqdn` re-issues the certificate for the new name, and enrolled Desktops get a signed pin update. It installs PostgreSQL, pgvector and Valkey from AppStream, creates the TLS certificate, opens port 8443 in firewalld and creates the first administrator.

#### Use your own PostgreSQL server

    sudo gtedge-server-setup --fqdn <your server name> --admin-email <your email> \
         --external-db postgres://gtes@<db host>:5432/gtes \
         --db-password-file /root/gtes-db-password --db-ca /path/to/db-ca.crt

The database needs PostgreSQL 16 with the pgvector extension and TLS. When you use your own database, install with `sudo dnf install --setopt=install_weak_deps=False ./gtedge-server-*.rpm` so the local PostgreSQL packages are skipped. The full guide is installed at /usr/share/doc/gtedge-server/README-RHEL.md.

## Install on macOS (Apple silicon or Intel)

The 1.0.7 macOS files are not on this release yet. Until they are added, use the files from the [1.0.6 release](https://github.com/GT-Edge-AI/gtedge-server/releases/tag/v1.0.6) with the steps below (file names with 1.0.6).

    shasum -a 256 -c SHA256SUMS-macos.txt
    tar xzf gtedge-server-1.0.6-macos-arm64.tar.gz
    cd gtedge-server-1.0.6-macos-arm64                  # Intel Macs: the macos-x64 file and folder
    sudo bash install.sh --fqdn <your server name> --admin-email <your email>

The server runs as launchd services and runs no AI models itself: connect a local model runner such as Ollama, LM Studio or MLX. The console temporary password is in /var/lib/gtedge-server/console-initial-password (root only).

## Update an installed server

From 1.0.7: in the console, open Server administration > Updates, then Check for updates and Update now. The page checks the file's SHA-256, backs up the database, installs, restarts and checks the new version, and rolls back with the cause shown if anything fails. Servers without internet access: download the file and SHA256SUMS on another computer, then use Upload package on the same page. Back up first. To switch console updates off, set GTES_UPDATES=off in /etc/gtedge-server/server.env.

From 1.0.6 or earlier (no Updates page yet), install the new package or bundle over the old one once. Back up the database first; database changes run automatically at start.

- RHEL, Rocky Linux, AlmaLinux: sudo dnf upgrade ./gtedge-server-1.0.7-1.el9.x86_64.rpm (the services restart).
- Ubuntu .deb: sudo apt install ./gtedge-server_1.0.7_amd64.deb (the services restart).
- Ubuntu install bundle: unpack the new bundle and run sudo scripts/install-single-node.sh --images-dir ./images --tag 1.0.7 (it backs up the database first; --rollback goes back).
- macOS: unpack the new file and run sudo bash install.sh again; it keeps your settings and data.

To see which release is installed, open Security, Integrity in the console (the Release line).

## Known limits

- Packages and repository metadata are unsigned.
- Console updates (Server administration > Updates) are covered by the release gates for .rpm and .deb packages; for the install bundle and macOS they are new and not yet gated. Back up the database first. A failed update puts the previous program back but does not restore the database by itself.

## License

GT Edge AI EULA. Includes 5 free commercial use licenses. No support included.
