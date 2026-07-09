# MCP governance config templates

Reference templates for controlling which [MCP servers](https://code.claude.com/docs/en/mcp)
Claude Code may load. They are based on the Claude Code admin documentation,
["Control MCP server access for your organization"](https://code.claude.com/docs/en/mcp-server-controls).

> ⚠️ **These are templates with placeholder values.** Hosts such as
> `mcp.example.com`, `*.internal.example.com`, `/usr/local/bin/approved-server.py`,
> and `unapproved-package` are examples from the docs — replace them with your
> real servers (or remove them) before deploying. Copy the file you want onto
> the target machine; nothing here is active just by living in the repo.

## Two different files

These templates cover **two distinct files** that are easy to confuse:

| File | Purpose | Keys |
|------|---------|------|
| `managed-mcp.json` | Deploy a **fixed set** of servers; takes *exclusive* control (only these load) | `mcpServers` |
| `managed-settings.json` | **Filter** which configured servers may load (allow/deny) | `allowedMcpServers`, `deniedMcpServers`, `allowManagedMcpServersOnly` |

`managed-mcp.json` *deploys* servers. The allow/deny lists *filter* servers
that were added by a user, a plugin, or `managed-mcp.json`. They are not a
registry and do not add servers on their own.

## Where each file goes (system paths, admin required)

`managed-mcp.json`:

| Platform | Path |
|----------|------|
| macOS | `/Library/Application Support/ClaudeCode/managed-mcp.json` |
| Linux / WSL | `/etc/claude-code/managed-mcp.json` |
| Windows | `C:\Program Files\ClaudeCode\managed-mcp.json` |

`managed-settings.json` (managed settings tier; for the allow/deny lists and
`allowManagedMcpServersOnly` to be *enforced*, they must come from a managed
source — MDM/registry/server-managed settings — not user/project settings):

| Platform | Path |
|----------|------|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Linux / WSL | `/etc/claude-code/managed-settings.json` |
| Windows | `C:\ProgramData\ClaudeCode\managed-settings.json` |

## Templates in this folder

| File | What it does |
|------|--------------|
| [`managed-mcp.fixed-set.json`](managed-mcp.fixed-set.json) | Deploy a fixed set (github + sentry + an internal stdio server); exclusive control |
| [`managed-mcp.disabled.json`](managed-mcp.disabled.json) | Empty server map — **disables MCP entirely** (nothing loads) |
| [`managed-settings.allow-deny.json`](managed-settings.allow-deny.json) | Allowlist (by URL/command) plus a denylist override |
| [`managed-settings.managed-only.json`](managed-settings.managed-only.json) | Lock the allowlist to managed settings only (`allowManagedMcpServersOnly`) |

## Applying on Windows (admin PowerShell)

```powershell
# Run PowerShell as Administrator

# Fixed server set (exclusive control):
New-Item -ItemType Directory -Force "C:\Program Files\ClaudeCode" | Out-Null
Copy-Item .\docs\mcp\managed-mcp.fixed-set.json "C:\Program Files\ClaudeCode\managed-mcp.json"

# OR the allow/deny settings:
New-Item -ItemType Directory -Force "C:\ProgramData\ClaudeCode" | Out-Null
Copy-Item .\docs\mcp\managed-settings.allow-deny.json "C:\ProgramData\ClaudeCode\managed-settings.json"
```

Verify, then **delete the file to revert**:

```powershell
claude mcp list                                            # shows what's loaded
Remove-Item "C:\Program Files\ClaudeCode\managed-mcp.json" # undo exclusive control
```

## Key behaviors to remember

- **`managed-mcp.json` is all-or-nothing.** Once present, *only* its servers
  load — your other MCP servers and claude.ai connectors stop loading (set
  `allowAllClaudeAiMcps: true` in managed settings to keep claude.ai connectors).
- **An empty `mcpServers: {}` disables MCP completely.**
- **Denylist always wins** and merges from every settings source; nothing
  overrides a denylist match.
- **`serverName`-only allowlists are not a security control** — users pick the
  name. Enforce with `serverCommand` / `serverUrl` entries.
- Blocked servers **disappear silently** from `/mcp` with no reason shown — tell
  affected users when you roll out a restriction.

See the full reference: https://code.claude.com/docs/en/mcp-server-controls
