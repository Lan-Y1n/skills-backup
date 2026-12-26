---
name: manage-skills
description: Manage the user's shared agent-skill library via skills-manager-cli — install, update, remove, deploy or undeploy skills per agent, manage presets, organize tags, search, and adopt existing skills. Use this whenever the user wants Claude Code, Codex, Cursor, or another agent to gain or lose a skill, wants to organize the central library, or asks what is installed or deployed. Prefer this over direct agent-folder installs because Skills Manager preserves source metadata, preset membership, updates, and cross-agent deployment state.
---

# Manage Skills (`skills-manager-cli`)

One central library at `~/.skills-manager/skills/` shared across agents. Keep three states separate:
- **Library**: install/remove controls ownership by Skills Manager.
- **Preset membership**: `presets add-skill/remove-skill` organizes only (stored internally as scenarios for Git Backup).
- **Deployment**: `skills deploy/undeploy` and `presets deploy/undeploy` control what each agent sees.

## Resolve the CLI first

Run once and substitute the printed path wherever `$SM` appears (never store `$SM` across shell calls — each command is a new shell):

```bash
D="$HOME/.skills-manager/bin"
B="$D/skills-manager-cli"; [ -e "$B" ] || B="$B.exe"   # .exe on Windows
if [ -s "$D/.version" ] && [ -x "$B" ]; then
  echo "$B"
elif [ -s "$D/.version" ] || [ -e "$B" ]; then
  echo BRIDGE_BROKEN
else
  P="$(command -v skills-manager-cli 2>/dev/null || true)"
  [ -x "$P" ] && echo "$P"
fi
```

- **Path under `~/.skills-manager/bin`** — app-published copy matching the desktop app; use it.
- **`BRIDGE_BROKEN`** — half-written copy. **Stop**; do not search for another CLI. Ask the user to open Skills Manager once to republish it.
- **Path from `PATH`** — CLI-only machine; usable, may lag behind a desktop app.
- **Nothing printed** — tell the user to install Skills Manager (or use `npx skills find` directly).

Always pass `--json` when parsing output (errors emit `ok=false`, `code`, `message` on stderr, non-zero exit).

### Refusal: `TARGET_CONFLICT`
A deploy never overwrites unmanaged files; nothing in the batch is applied. Report the exact `details.conflicts[].path` entries, confirm they are untouched, and offer two options: `skills adopt`, or move aside and retry. Never delete them for the user.

## Core Commands

### Search & Install
```bash
"$SM" --json skills search "react performance" --limit 5   # show top 1–3 with install counts (10K+ battle-tested; <100 inspect carefully)
"$SM" skills install vercel-labs/agent-skills@react-best-practices
"$SM" skills install https://github.com/foo/bar/tree/main/skills/baz   # /tree/branch/subpath for subdirs
"$SM" skills install ./my-skill
"$SM" skills install foo/bar --skillssh   # or --local / --git when ambiguous
```
Ref resolution: `./`, `../`, `/`, `~/` → local; `://`, `.git`, `git@` → git; `owner/repo`, `owner/repo/skill`, `owner/repo@skill` → skillssh; else error. Install defaults to **library-only** — follow with explicit `skills deploy <skill> --agent <key>`, then verify with `skills list` / `skills show <name>`.

### Update / Check
```bash
"$SM" skills check --all                # dry-run probe; local-only skills report skipped: true
"$SM" skills update <skill-or-id>       # or --all
```
- Updates replace the skill directory wholesale. If extra local files would be deleted, the CLI leaves the skill untouched and returns `refreshed: false` with `held_back_removals: ["library: ..."]` (field omitted when empty). This is **not a failure and not retryable** — show those paths to the user; only the desktop app can confirm removal.
- Edits to files that the new version *also* ships are overwritten silently — warn users keeping local customizations inside a skill folder.

### Remove
```bash
"$SM" skills remove <skill> --dry-run   # preview first when removing >1
"$SM" skills remove <skill> --yes       # required; --json does NOT auto-confirm
```
Deletes library copy, all agent deployments, and DB row (irreversible without reinstall). Prefer UUIDs when duplicate names exist.

### Deploy / Undeploy / Status
```bash
"$SM" skills deploy <skill>... --agent claude_code --agent codex --dry-run
"$SM" skills undeploy <skill>... --agent codex
"$SM" --json skills status <skill>      # also surfaces stale rows from removed custom agents
```
Always require at least one explicit `--agent`. Never use deprecated `skills enable/disable` (they do not change deployment). Legacy exclusive sync (`skills sync [--dry-run] [--preset "Web Dev"] [--tool claude_code]`) applies only to the old single active preset.

### Adopt Unmanaged Skills
```bash
"$SM" skills adopt ~/.claude/skills --dry-run
"$SM" skills adopt ~/.claude/skills     # imports as source_type=local (auto-skips already managed)
"$SM" skills adopt ~/.claude/skills/foo --git-url https://github.com/org/repo/tree/main/foo
"$SM" skills adopt ~/.claude/skills/foo --git-url https://github.com/org/repo --git-subpath foo  # "" for repo root
```
`--git-url` works only while unmanaged (on already-adopted skills, `--dry-run` shows `skipped` and real run errors late). Never remove-and-reinstall to add a git source (drops id, tags, presets, deployments); use `set-source` instead.

### Re-point Git Source (`set-source`)
```bash
"$SM" --json skills set-source <skill> --git-url you/skills --subpath my-skill --dry-run
"$SM" skills set-source <skill> --git-url https://github.com/you/skills/tree/main/my-skill
```
Updates in place (preserves id, tags, presets, deployments). Uses `--subpath` (not `--git-subpath`; `""` for repo root with `SKILL.md`) and optional `--branch`. `content_changed` is a boolean comparing the new source to the **recorded** library hash (not fresh disk edits); if `false`, library edits survive (copy-mode deployments re-sync). **Never pass `--force` on the user's behalf** — it overwrites the library copy wholesale with no `held_back_removals` safeguard.

### Tags & Organization Queries
```bash
"$SM" skills tag add|remove|set <skill> web frontend
"$SM" skills tag rename frontend web
"$SM" skills tag delete obsolete --dry-run && "$SM" skills tag delete obsolete --yes
"$SM" skills tag list [<skill>]
"$SM" --json skills list --untagged | --no-preset | --tag frontend | --preset "Web Dev" | --deployed-to codex
```
The legacy `enabled` field is not deployment state; inspect `preset_ids`, `presets`, `deployed_to`, `tags`, `source_type`.

### Presets
```bash
"$SM" presets list | current | show "Web Dev"
"$SM" presets create "Web Dev" --description "Frontend work"
"$SM" presets update "Web Dev" --name "Frontend" --description "..."
"$SM" presets delete "Old" --dry-run && "$SM" presets delete "Old" --yes
"$SM" presets add-skill|remove-skill <preset> <skill>...
"$SM" presets deploy <preset> [--agent codex]      # additive; no --agent = all enabled coding agents
"$SM" presets undeploy <preset> [--agent codex]    # no --agent = every agent with target rows (even disabled/removed)
"$SM" --json presets status <preset>
```
Use additive `deploy`/`undeploy`, not legacy exclusive `apply`/`deactivate`. Organization commands never deploy/undeploy implicitly.

### Health & Agents
```bash
"$SM" --json repo status    # read-only: base dir, skill/preset counts, active preset
"$SM" --json agents list    # read-only: detected agents and target paths
"$SM" agents enable codex   # enables globally and re-syncs legacy active preset if any
"$SM" agents disable codex  # MUTATION: removes every managed deployment for that agent
```
Use `skills undeploy` / `presets undeploy` to remove only one skill/preset without disabling the whole agent.

## Quick Workflows & Pitfalls
- **Find & install**: `skills search` → confirm 1–3 hits → `skills install <ref>` → `skills deploy <skill> --agent <key>` → `skills status <name>`.
- **List installed**: `"$SM" --json skills list` (focus on `presets`, `deployed_to`, `tags`, `source_type`).
- **Missing after install / preset edit**: install and preset membership are non-deploying; follow with `skills deploy` or `presets deploy`.
- **Bulk safety**: always `--dry-run` before bulk remove/deploy/undeploy/tag delete/preset delete, and `check` before `update`.
