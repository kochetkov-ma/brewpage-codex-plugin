---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-22"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|
| `skills/brewpage-publish/**` | check | - | vendored copy of an upstream commit: a stale fact is reported for upstream, an edit here breaks `tools/vendor-skill.py check` |
| `.claude/agents/skill-vendor.md` | edit | skill-vendor | it knows the vendored domain |
| `.claude/agents/plugin-package.md` | edit | plugin-package | it knows the package domain |

## Facts

| Claim | How to verify |
|---|---|
| the vendored skill equals the recorded upstream commit, with its member count and User-Agent version | `python3 tools/vendor-skill.py check --upstream ../claude-brewcode` |
| plugin version | `rg -n '"version"' .codex-plugin/plugin.json` |
| upstream commit, directory and plugin version of the copy | `rg -n '"upstream_commit"\|"upstream_directory"\|"plugin_version"' PROVENANCE.json` |
| members of the skill and their modes | `rg -n "'100(644\|755)'" tools/vendor-skill.py` |
| subcommands and options of the vendor script | `python3 tools/vendor-skill.py --help` |
| pinned versions of the workflow actions | `rg -n 'uses:' .github/workflows/hol-plugin-scanner.yml` |
| score and severity limits of the scanner | `rg -n 'min_score\|fail_on_severity' .github/workflows/hol-plugin-scanner.yml` |
| when the scanner runs | `rg -n -A5 '^on:' .github/workflows/hol-plugin-scanner.yml` |
| what is kept out of the Codex package | `rg -n '' .codexignore` |
| what this repository ignores | `rg -n '' .gitignore` |
| address of the shipped MCP server | `rg -n '"url"' .mcp.json` |

## House rules

| What | Rule |
|---|---|
| After an edit of the team profiles | `claude plugin validate .claude/agents` must pass |
| Shipped files | `.mcp.json`, `.codex-plugin/`, `skills/` and `assets/` are the product: never changed by a sync |
| Public repository | no home folder path, private address, private project or server in any file |
| Order of a release | stands in both `skill-vendor` and `plugin-package`: change the two together |
