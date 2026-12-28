---
last_updated: "2026-12-23"
update_every: 10d
---

# BrewPage Codex plugin

This repository packages a Codex plugin, not the hosted MCP server. Check the [manifest](.codex-plugin/plugin.json) and [MCP configuration](.mcp.json) when changing discovery or connection instructions.

- See the [README](README.md) for requirements and refresh steps. Fix the skill upstream in `claude-brewcode/brewdoc/skills/publish` and run `node .codex/scripts/sync-brewpage-publish.mjs` there: it generates `openclaw/brewpage-publish`, where only `LICENSE`, `README.md` and the OpenClaw version are edited by hand. Then refresh the [vendored skill](skills/brewpage-publish/SKILL.md) and its references from the reviewed commit. Preserve the generated `PROVENANCE.json`.
- With that repository checked out alongside this one, run `python3 tools/vendor-skill.py check --upstream ../claude-brewcode` to validate the recorded version and files. Check the [plugin scanner](.github/workflows/hol-plugin-scanner.yml) on the PR.
- For disclosure guidance read [SECURITY.md](SECURITY.md). Keep drafts local during setup checks; do not publish or include credentials or management links.
