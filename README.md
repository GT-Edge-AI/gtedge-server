# GT Edge AI Server: downloads

Release downloads for **GT Edge AI Server** (Gen 4), the private AI gateway, model catalog and admin console from GT Edge AI. This repository holds downloads and install steps only. It contains no source code.

- Includes 5 free commercial use licenses.
- Server allows 5 desktop apps with SAD turned on, for testing.
- No support included. For support or more licenses, contact sales: https://gtedge.ai

Get the files from the [Releases page](https://github.com/GT-Edge-AI/gtedge-server/releases). More: https://gtedge.ai/server

## Current release: 1.0.0-preview.1 (pre-release)

Unsigned preview. Check each download against SHA256SUMS before you install it.

| For | File |
|---|---|
| Ubuntu Server 24.04 or 22.04, x86-64 | gtedge-server-1.0.0-preview.1-linux-amd64.tar.gz |
| RHEL 9.4 or later, Rocky Linux 9, AlmaLinux 9 (x86-64) | gtedge-server-1.0.0.preview.1-1.el9.x86_64.rpm |
| RHEL 10, Rocky Linux 10, AlmaLinux 10 (x86-64) | gtedge-server-1.0.0.preview.1-1.el10.x86_64.rpm |
| NVIDIA DGX Spark (DGX OS 7), Ubuntu Server 24.04 or 22.04, ARM64 | gtedge-server-1.0.0-preview.1-linux-arm64.tar.gz |
| RHEL 9.4 or later, Rocky Linux 9, AlmaLinux 9 (ARM64 / aarch64) | gtedge-server-1.0.0.preview.1-1.el9.aarch64.rpm |

Check a download:

    sha256sum -c SHA256SUMS --ignore-missing

## Install on Ubuntu Server 24.04 or 22.04

x86-64 is shown. On NVIDIA DGX Spark (DGX OS 7) or another ARM64 machine, use the `linux-arm64` file and folder instead.

```bash
sha256sum -c SHA256SUMS --ignore-missing
tar xzf gtedge-server-1.0.0-preview.1-linux-amd64.tar.gz
cd gtedge-server-1.0.0-preview.1-linux-amd64
sudo scripts/install-single-node.sh --host ai.example.com --admin-email you@example.com --images-dir ./images
```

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

    sudo dnf install ./gtedge-server-1.0.0.preview.1-1.el9.x86_64.rpm     # .el10 file on RHEL 10, .el9.aarch64 file on ARM64
    sudo gtedge-server-setup --host <your server name> --admin-email <your email>

Then open https://<your server name>:8443 in a browser. Give your users the CA certificate from /etc/gtedge-server/tls/ca.crt.

The setup is safe to run again. It installs PostgreSQL, pgvector and Valkey from AppStream, creates the TLS certificate, opens port 8443 in firewalld and creates the first administrator.

#### Use your own PostgreSQL server

    sudo gtedge-server-setup --host <your server name> --admin-email <your email> \
         --external-db postgres://gtes@<db host>:5432/gtes \
         --db-password-file /root/gtes-db-password --db-ca /path/to/db-ca.crt

The database needs PostgreSQL 16 with the pgvector extension and TLS. When you use your own database, install with `sudo dnf install --setopt=install_weak_deps=False ./gtedge-server-*.rpm` so the local PostgreSQL packages are skipped. The full guide is installed at /usr/share/doc/gtedge-server/README-RHEL.md.

## Known limits of this preview

- Packages and repository metadata are unsigned.
- ARM64: Ubuntu bundle and RHEL 9 rpm. A RHEL 10 ARM64 rpm will follow later.
- Upgrades from one preview to the next are not tested yet.

## License

GT Edge AI EULA. Includes 5 free commercial use licenses. Server allows 5 desktop apps with SAD turned on, for testing. No support included.

Contact sales for support or more licenses: https://gtedge.ai
