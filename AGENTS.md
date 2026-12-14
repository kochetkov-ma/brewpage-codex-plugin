# BrewPage Codex plugin

This repository packages a Codex plugin, not the hosted MCP server. Check the [manifest](.codex-plugin/plugin.json) and [MCP configuration](.mcp.json) when changing discovery or connection instructions.

- Follow the [README](README.md) for installation and refreshes. Edit the upstream `claude-brewcode/openclaw/brewpage-publish` source, then refresh the [vendored skill](skills/brewpage-publish/SKILL.md) and its references from the reviewed commit. Preserve the generated provenance in `PROVENANCE.json`.
- With that repository checked out alongside this one, run `python3 tools/vendor-skill.py check --upstream ../claude-brewcode` to validate the recorded version and files. Check the [plugin scanner](.github/workflows/hol-plugin-scanner.yml) on the PR.
- For disclosure guidance read [SECURITY.md](SECURITY.md). Keep drafts local during setup checks; do not publish or include credentials or management links.
