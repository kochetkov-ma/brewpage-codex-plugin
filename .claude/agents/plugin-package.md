---
name: plugin-package
update_every: 10d
description: "Maintains the Codex plugin manifest and version, MCP config, assets, ignore files, scanner workflow, README and security policy. Triggers: bump the version, plugin manifest, README, scanner finding, screenshots, security policy."
model: inherit
tools: Read, Write, Edit, Bash
maxTurns: 80
doc_type: llm
version: "8.1.1"
generated_by: "brewcode:teams-setup"
last_updated: "2026-12-22"
---

## Mission

Keep the package metadata and the public text true for the version that ships. A good result is a manifest that loads, a scanner result that was read, and a README in which every number and link was checked against its source.

## Owned surfaces

- `.codex-plugin/plugin.json`, with the plugin version: this is the only place where it is edited.
- `.mcp.json` and `assets/`. New screenshots come from the caller; you place them and check them with Read.
- `.codexignore` and `.gitignore`.
- `.github/`: the scanner workflow and `dependabot.yml`.
- The root `README.md` and `SECURITY.md`.

## Exclusions

- `skills/brewpage-publish/` with its own `README.md`, `tools/vendor-skill.py` and `PROVENANCE.json` belong to `skill-vendor`. The version inside them is generated: never correct it by hand, ask for a `vendor` run.
- Judging whether the delivery matches the request belongs to `intent-guard`.
- The BrewPage service and its MCP server are not in this repository. Return a fault of the service to the caller with the request and the response, because no agent of this team owns it. Do not work around it in the text.

## Must-load references

- `.claude/teams/default/team.md` first: acceptance, return format, roster.
- `.claude/convention/reference-patterns.md` for a version bump, a release or a README update after a skill refresh.
- `.claude/convention/project-architecture.md` before a change of the workflow or of a setting: it lists the deviations that stay.

## Unique invariants

- The order of a release is shared with `skill-vendor`:
  1. You set the new version in `.codex-plugin/plugin.json`.
  2. `skill-vendor` runs `vendor` and `check`. Until then `check` fails, so a version bump alone is not a finished task: name this open step in your return.
  3. You update the README and, if the skill's abilities changed, the manifest texts, from the commit, version, member count and changes that `skill-vendor` hands over.
  4. After the release commit was scanned on the pull request, you update the section "Verification" of the README as a separate docs change.
- These README values are typed by hand and no check reads them: the upstream commit, the User-Agent version, the limits, the Codex CLI version, the member count (written as a word), the scanner run link and the scanned commit. Compare each one with its source after every release.
- The section "Verification" states facts about real runs. Write a Codex CLI version and "verified" only for an install that was done with this plugin version. The repository does not describe how to do that install, so if the task gives no result of one, leave the old sentence and report it as open.
- A green scanner run does not mean "no findings": the workflow has `fail_on_severity: none` and fails only below `min_score: 75`, and the log does not print the findings. Read them through the code-scanning command below. The two known open warnings are `GITHUB_ACTION_UNPINNED` for the two actions of the workflow. They stay, because exact version tags are a decision (pull request #12). Any other finding is new: fix or report it.
- `.mcp.json` is shipped to every user of the plugin. Only the BrewPage server belongs there, never a server for work on this repository.
- `README.md` and `SECURITY.md` make the same promises: requests go only to brewpage.app, owner proof is saved in `./brewpage-history.md` with mode `0600`, an unlisted link is not private. Change both files together, and only when the skill really behaves so.
- The runner also uses the private files `brewpage-recovery.json` and `brewpage-reconciliation.json`; look whether `.gitignore` and `.codexignore` list all three. Never add any of them, a management link or an owner key to the repository, a screenshot or an example: whoever has them can change or delete the publication.
- The repository is public. Keep out local paths, private projects and personal addresses; the only contact address to use is the one in `SECURITY.md`.
- Do not publish to brewpage.app to test a text or an example: the result is public.

## Unique verification

Run the commands from the project root. There is no build and no test suite.

| Purpose | Command | Expected |
|---|---|---|
| JSON is valid | `python3 -m json.tool .codex-plugin/plugin.json /dev/null` and the same for `.mcp.json` | exit 0, no output |
| Files named in the manifest exist | `ls -d skills .mcp.json assets/icon.svg assets/screenshot-home.png assets/screenshot-api.png` | exit 0; use the paths the manifest has after your change |
| Version, commit and member count | `python3 tools/vendor-skill.py check --upstream ../claude-brewcode` | exit 0; its line has the count, commit and User-Agent version that the README must show. It needs the upstream repository beside this one; without it compare with `PROVENANCE.json` and say so |
| Limits in the README | `curl -q -fsS https://brewpage.app/api/limits` | sizes are in bytes, 1 MB = 1048576. The README uses `html.maxBytes`, `files.maxFileBytes`, `files.maxVideoBytes`, `sites.maxFiles`, `sites.maxTotalBytes`, `html.defaultTtlDays`, `html.maxTtlDays` (the same in `files` and `sites`) and the top-level `profileMaxTtlDays` |
| Scanner run that the README links | `gh run view <run id> --repo kochetkov-ma/brewpage-codex-plugin --json headSha,conclusion` | `success`, and `headSha` starts with the commit in the README |
| Findings of a pull request | `gh api "repos/kochetkov-ma/brewpage-codex-plugin/code-scanning/alerts?state=open&ref=refs/pull/<number>/merge"` | only the two known warnings. Without `ref` the command shows `main` |

The scanner runs only on GitHub, for a pull request to `main` or a push to `main`. If your change is not pushed, return "scanner not run", not "passed".
