---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Reference patterns

## Skill refresh and release

| Work | Copy from | Keep / trap |
|---|---|---|
| Refresh the vendored skill | `tools/vendor-skill.py::sync` | Set the new version in `.codex-plugin/plugin.json` first, then run `vendor` with the full 40-character commit; it reads committed objects, so uncommitted upstream edits are silently left out |
| Bump only the plugin version | `.codex-plugin/plugin.json` | Run `vendor` again with the commit recorded in `PROVENANCE.json`: the version is written into three skill files and the provenance, `check` fails until then |
| Upstream skill gained a file | `tools/vendor-skill.py::MEMBERS` | Add path and mode before `vendor`, else it stops with "unexpected upstream path or mode"; a new subfolder also goes into `directories` in `tools/vendor-skill.py::sync` |
| Upstream skill lost a file | `tools/vendor-skill.py::MEMBERS` | Remove the entry and delete the local copy; `vendor` never deletes, it refuses the leftover file |
| README after a refresh | `README.md` | Upstream commit, User-Agent version and the limits text are typed by hand; `check` does not read this file |
| Record the release checks | `README.md` | Separate docs commit after the release commit: Codex CLI version, member count, scanner run link, scanned commit; the version tag sits on this docs commit (0.2.0, 0.2.2, 0.2.3) |

## Python tooling

| Work | Copy from | Keep / trap |
|---|---|---|
| New maintenance script | `tools/vendor-skill.py::main` | Standard library only, placed in `tools/`; any extra file under `skills/brewpage-publish/` makes `vendor` and `check` fail |
| Read upstream content | `tools/vendor-skill.py::source_files` | From the pinned commit through `tools/vendor-skill.py::git`, never from the upstream working tree |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `skills/brewpage-publish/scripts/history.py::git` | Made for a user's workspace: filtered environment, return code 1 allowed, replace refs honoured | `tools/vendor-skill.py::git` |
| `skills/brewpage-publish/scripts/brewpage-lib.sh::BP_UA` | Looks like a constant to bump, but `vendor` generates it | the version in `.codex-plugin/plugin.json`, then `vendor` |
