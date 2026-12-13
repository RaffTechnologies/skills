---
name: raff
description: Work with Raff cloud (rafftechnologies.com) for the user: Linux and Windows servers, managed databases (PostgreSQL, MySQL, Valkey, ClickHouse, Kafka), apps and Kubernetes. Use when the user asks to create, inspect, change or delete Raff resources, connect a project to a Raff database, or write Raff Terraform or CLI commands.
---

# Raff

Raff is a cloud platform: Linux and Windows servers, managed databases, app hosting and managed Kubernetes. There are three ways to drive it. Pick the first one that is available.

1. **Raff MCP server** (best for chat and coding agents): `https://mcp.rafftechnologies.com/mcp`
2. **`raff` CLI**: scripts and one-off commands in a terminal
3. **Terraform provider** `rafftechnologies/raff`: infrastructure kept in code

## 1. MCP server

If a `raff` MCP server is connected, use its tools. If it is not, offer to add it:

- Claude Code: `claude mcp add --transport http raff https://mcp.rafftechnologies.com/mcp`, then `/mcp` to sign in
- Cursor: add `{"mcpServers": {"raff": {"url": "https://mcp.rafftechnologies.com/mcp"}}}` to `.cursor/mcp.json`
- Any other client with remote MCP support: the URL above, OAuth sign-in

On a machine without a browser, send a Raff API key instead: header `Authorization: Bearer raff_...`. Never write the key into a file that is committed.

Rules when using the tools:

- `create_database` with no arguments gives a free PostgreSQL and its connection string. Put it in `.env` (for example `DATABASE_URL`), not in code.
- `run_query` only reads. `run_sql` changes data or schema: say what it will change before running it.
- Paid creates and upgrades return a quote first. Show the user the price and wait for a clear yes before calling again with `confirm_monthly_price_usd`.
- Deletes need the resource's exact name. Confirm with the user first: a deleted server or database cannot be brought back.
- Passwords are never shown in chat. Server passwords are emailed to the account owner; database passwords are on the database's page in the Raff dashboard.
- `search_docs` answers questions about Raff from the documentation.

## 2. CLI

Install: download a release from https://github.com/RaffTechnologies/raff-cli/releases, or `go install github.com/rafftechnologies/raff-cli/cmd/raff@latest`.

Sign in with an API key: `raff configure`, or set `RAFF_API_KEY` (and optionally `RAFF_PROJECT_ID`) in the environment.

Main command groups: `raff vm`, `raff database`, `raff kubernetes`, `raff apps`, `raff volume`, `raff vpc`, `raff ip`, `raff ssh-key`, `raff security-group`, `raff backup`, `raff snapshot`, `raff project`, `raff pricing`. Run `raff <group> --help` for the exact flags before using one; plan IDs come from `raff pricing`.

## 3. Terraform

```hcl
terraform {
  required_providers {
    raff = {
      source  = "rafftechnologies/raff"
      version = "~> 0.4"
    }
  }
}

provider "raff" {}  # reads RAFF_API_KEY and RAFF_PROJECT_ID
```

Resources include `raff_vm`, `raff_volume`, `raff_vpc`, `raff_ip`, `raff_ssh_key`, `raff_security_group`, `raff_backup_schedule`, `raff_snapshot` and `raff_project`. Databases, apps and Kubernetes clusters are managed through the MCP server or the CLI.

## Links

- Documentation: https://docs.rafftechnologies.com
- MCP server guide: https://docs.rafftechnologies.com/products/ai/mcp
- API keys: https://docs.rafftechnologies.com/products/manage/team-projects/quickstart-guides/generate-api-key
