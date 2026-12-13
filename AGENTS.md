# BrewPage Codex plugin

This repository packages a Codex plugin, not the hosted MCP server. Check the [manifest](.codex-plugin/plugin.json) and [MCP configuration](.mcp.json) when changing discovery or connection instructions.

- For installation and skill refreshes, follow the [README](README.md). The [publishing skill](skills/brewpage-publish/SKILL.md) and its references are vendored from Claude BrewCode. Change the source upstream, not these copies.
- With that repository checked out alongside this one, run `python3 tools/vendor-skill.py check --upstream ../claude-brewcode` to validate the recorded version and files. Check the [plugin scanner](.github/workflows/hol-plugin-scanner.yml) on the PR.
- For disclosure guidance read [SECURITY.md](SECURITY.md). Keep drafts local during setup checks; do not publish or include credentials or management links.
