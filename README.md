# DCC-MCP Poly Haven Assets

<p align="center">
  <img src="docs/assets/dcc-asset-polyhaven.svg" alt="DCC-MCP · POLYHAVEN-ASSETS" width="600">
</p>

## Agent workflow

AI agents can use `dccmcp` for discovery and calls; the default local
profile may call an instance directly, while gateway routing is available.
IDE users may use the MCP endpoint. Prefer typed skills and tools over raw scripts.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents.
The `dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is
missing, even when an older `dcc-mcp-cli` exists, ask the user before
installing the latest official release:

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI. In CLI v0.23.3, a later
regular command such as `dccmcp list` can attempt to apply the staged update at
startup. `--version`, `--help`, `update inspect`, and `update discover` exit
before that path. `doctor` skips automatic update maintenance, as does
`--no-update-maintenance` even for `list`. This does not update a running
`dcc-mcp-server`; update that server in its own environment.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the returned next_step before calling the selected tool.
dccmcp call <tool-slug> --json '{"key":"value"}'
```

`dcc-types` reports release-catalog support; `list` reports live sessions. If a
search returns a `next_step`, follow it to load a skill, describe the tool, or call it as directed. For post-task improvement,
route task calls with `--require-gateway --agent-session-id <task-id>`, then
query `dccmcp stats --range 24h --session-id <task-id>`. Direct local MCP
calls are not included in gateway statistics. Pass the bounded evidence to
the `review_skill_improvement` prompt from `dcc-mcp-skills-creator`.


Search and download CC0 assets from Poly Haven.

Poly Haven asks API clients to send a unique User-Agent. This skill does that
and keeps the implementation to simple search/list/download tools.

Downloads return a validated `asset_descriptor` with the preferred local file, Poly Haven source
URL, CC0 license, and dependency paths for a DCC adapter import skill.

## Example result

![A rendered red Barrel_01 asset imported into Blender](docs/images/polyhaven-barrel-01.jpg)

This image was produced through the real workflow: `download_polyhaven_asset`
downloaded `Barrel_01`, its `asset_descriptor` was passed to the Blender import
skill, and Blender rendered the result. The showcased asset is
[Barrel_01](https://polyhaven.com/a/Barrel_01) from Poly Haven, licensed under
[CC0 1.0](https://polyhaven.com/license).

## Install

```bash
dccmcp marketplace add dcc-mcp/dcc-asset-polyhaven
dccmcp marketplace install dcc-asset-polyhaven
```

## Tools

- `search_polyhaven_assets`
- `list_polyhaven_files`
- `download_polyhaven_asset`
