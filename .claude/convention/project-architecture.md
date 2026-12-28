---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Project architecture

## Where things live

| Surface | Path | Note |
|---|---|---|
| Plugin version | `.codex-plugin/plugin.json` | Only place to edit it; `tools/vendor-skill.py::sync` carries it into the skill and `PROVENANCE.json` |
| Difference from upstream | `tools/vendor-skill.py::adapt` | The User-Agent is the only change made to the copy; any other Codex-specific text has no home in the skill folder |
| Runner entry | `skills/brewpage-publish/scripts/brewpage-run.sh` | The only script the skill calls; it sources `skills/brewpage-publish/scripts/brewpage-lib.sh` |
| Writes to BrewPage | `skills/brewpage-publish/scripts/brewpage-lib.sh::bp_request` | Single sender of publishes and updates; the read-only `limits` command has its own `curl` |
| Owner history and recovery files | `skills/brewpage-publish/scripts/history.py::main` | Single writer of both, locks and permissions included |
| Local file and ZIP checks | `skills/brewpage-publish/scripts/publish.mjs` | Offline, never uploads; exit 2 means a person must confirm |

## Build, generated code, migrations

| What | Path | Trap |
|---|---|---|
| Vendored skill folder | `skills/brewpage-publish/` | CI never compares it with upstream: a hand edit passes the pull request and only the local `check` finds it |
| Member check | `tools/vendor-skill.py::sync` | Also fails on git-ignored strays such as `.DS_Store` and on modes other than exactly 0644 or 0755 (a clone made with umask 002) |
| User-Agent rewrite | `tools/vendor-skill.py::adapt` | Needs exactly one `BP_UA` line in the upstream library; the OpenClaw product and version anywhere without the full value stops `vendor` |
| Plugin scanner | `.github/workflows/hol-plugin-scanner.yml` | `fail_on_severity` is `none`: a green run can still carry findings, read them before you write "no findings" |
| Trying the runner | `skills/brewpage-publish/scripts/history.py::main` | A saved publish started in this repository appends lines to `.gitignore`; start it from another folder |

## Deliberate deviations

| Path | Why it stays |
|---|---|
| `skills/brewpage-publish/README.md` | Describes OpenClaw install paths because it is the upstream text; Codex instructions belong in `README.md` |
| `.github/workflows/hol-plugin-scanner.yml` | Actions are pinned to exact version tags by decision (#12), replacing commit hashes; do not switch back on a scanner warning |
