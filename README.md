# Reverse Engineer Anything (REA) Plugin

Demand-paged plugin bundling the REA reverse-engineering workflow skill and references for shipped binaries, firmware images, managed/JS/Electron bundles, Android APKs, and packet/signal captures.

## Demand-Paged Activation

Ships with `"disabled": true` in `plugin.json` so the 207-tool REA MCP catalog does not dilute everyday context. Toggle it live via `[rea-re](customization://rea-re)` when reverse engineering or inspecting captures.

## Optional Local MCP Setup

Local `mcp_config.json` and `venvs/` are intentionally gitignored. Register your local REA executable path in `mcp_config.json` without committing machine-specific paths.

## Verification

```sh
python -B scripts/verify_plugin.py --install-hooks
python -B scripts/verify_plugin.py
```

## Credits & Attribution

`skills/reverse-engineer-anything` is bundled from upstream `rea-agents` (`https://github.com/morluto/rea`); preserve upstream attribution and license terms when redistributing.
