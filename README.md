# Domail CLI Scoop Bucket

Official Scoop bucket for installing **[`domail-cli`](https://github.com/domail-io/domail-cli)** (the command-line client and MCP server for Domail) on Windows.

> **Prerequisite**: This package installs the **`domail` client CLI** — not the Domail server itself. To use it, you need an active **Domail Cloud** tenant or **Domail On-Premise VM** instance ([get started at domail.io](https://domail.io)).

## Installation

```powershell
scoop bucket add domail-io https://github.com/domail-io/scoop-bucket
scoop install domail
```

## Quick Start

```powershell
# Authenticate against your Domail instance
domail login --url https://<tenant>.cloud.domail.io --username admin

# Verify connectivity
domail status
```

Manifests in this repository are managed automatically by GoReleaser when new releases are tagged in [`domail-io/domail-cli`](https://github.com/domail-io/domail-cli).
