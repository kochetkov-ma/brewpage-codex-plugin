---
last_updated: "2026-12-23"
update_every: 10d
---

# BrewPage Codex plugin

Before creating or editing a file with `update_every`, read `.claude/freshness.md` once per session and follow it.

This repository packages a Codex plugin, not the hosted MCP server. Check the [manifest](.codex-plugin/plugin.json) and [MCP configuration](.mcp.json) when changing discovery or connection instructions.

- See the [README](README.md) for requirements and refresh steps. Fix the skill in `claude-brewcode/brewdoc/skills/publish` or, for text inserted by the sync script, fix the script itself. From `claude-brewcode`, run `node .codex/scripts/sync-brewpage-publish.mjs` to regenerate `openclaw/brewpage-publish`. Edit only `LICENSE`, `README.md` and the OpenClaw version there by hand. Then refresh the [vendored skill](skills/brewpage-publish/SKILL.md) and its references from the reviewed commit. Preserve the generated `PROVENANCE.json`.
- Before refreshing, add each new vendored reference's path and file mode to `tools/vendor-skill.py`. With `claude-brewcode` checked out alongside this repository, run `python3 tools/vendor-skill.py check --upstream ../claude-brewcode` to validate the recorded version and files. Check the [plugin scanner](.github/workflows/hol-plugin-scanner.yml) on the PR.
- For disclosure guidance read [SECURITY.md](SECURITY.md). During setup checks, explicitly request local-only drafts. A bare file, folder or text defaults to `publish`. Do not publish or include credentials or management links during setup checks.
