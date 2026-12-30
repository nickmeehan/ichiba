---
name: verify-ichiba
description: Drive the ichiba Claude Code plugin marketplace the way its users do, from a local checkout or a pushed branch, inside a throwaway Claude config. Adds the marketplace, installs plugins, starts a session that loads their skills, agents and hooks, and runs a skill on one cheap model turn. Use to prove a change to marketplace.json, a plugin manifest, a skill, an agent or a hook works for someone who installs it, or when asked to verify, smoke-test or demo ichiba.
---

# Verify ichiba

ichiba is a Claude Code plugin marketplace. Its users run `claude plugin marketplace add nickmeehan/ichiba`, install
plugins from it, and use those plugins' skills, agents and hooks in their sessions. That install-and-use path is the
surface. There is no server and no UI: every drive is a `claude` command.

`control-ichiba`, in this folder, runs each drive inside a run: `$TMPDIR/verify-ichiba/<run-id>/`, with its own
`CLAUDE_CONFIG_DIR` (`config/`), an empty project dir (`project/`) and `evidence/`. A run never reads or writes your own
`~/.claude` plugins, settings or marketplaces. That matters here: your own config already knows a marketplace named
`ichiba`, from GitHub, and a checkout added beside it would collide. Plugin hooks still run as you, with your `HOME`.
Runs are isolated from each other, so several can run side by side under different run ids. Drive only runs you
launched.

Run every command from the repo root. Pick a fresh run id per verification, such as `skill-fix-1`: letters, digits,
`.`, `_` and `-`.

## Launch

```bash
.claude/skills/verify-ichiba/control-ichiba launch <run-id>
```

This creates the run dir and adds this checkout as the `ichiba` marketplace. It is a Folder source, read live, so
uncommitted edits are included. It is ready when it prints `✔ Successfully added marketplace: ichiba` and then
`ready: <run dir>`. Launch refuses a run id that already exists, and it installs no plugins: each feature's
preconditions install what that feature needs.

To verify what users get, launch from a pushed branch instead. This clones it over SSH, the same path as
`claude plugin marketplace add nickmeehan/ichiba`:

```bash
.claude/skills/verify-ichiba/control-ichiba launch <run-id> nickmeehan/ichiba#<branch>
```

There is nothing to keep alive between drives. Teardown is Cleanup.

## Doctor

```bash
.claude/skills/verify-ichiba/control-ichiba doctor <run-id>
```

Doctor is read-only. Run it first, and again whenever anything looks off. It prints these lines:

- The `claude` version.
- The run's marketplace: `{"name":"ichiba","source":"directory","path":"<this checkout>"}` or
  `{"name":"ichiba","source":"github","repo":"nickmeehan/ichiba","ref":"<branch>"}`.
- `revision: <short sha>, <n> uncommitted paths` for what the marketplace reads.
- `claude plugin validate` on the marketplace. It should end `✔ Validation passed` or `✔ Validation passed with warnings`.
- `model drives: your login is available` or `model drives: no login, so run-a-skill cannot run`.

It exits non-zero when the run has no ichiba marketplace or validation fails. Do not drive the run until that is fixed.

## Drive

Read [features/README.md](features/README.md), then the feature file for what you are proving. Every drive goes through
the helper:

- `control-ichiba claude <run-id> <args...>` runs any `claude` command in the run (run config, cwd = run project). Use
  it for `plugin marketplace ...` and `plugin install|uninstall|list|details`. Pass `--json` where it is offered and
  assert with `jq`.
- `control-ichiba session <run-id> [prompt]` starts a session in the run project the way `claude` does when a user
  opens it. Installed plugins load from the run's settings and their SessionStart hooks run. Then it prints
  stream-json: `hook_started` and `hook_response`, `system` `init` (with `plugins`, `skills`, `slash_commands` and
  `agents`), the replayed prompt, and a result. The run config has no login, so the turn ends `Not logged in` (`"error":
  "authentication_failed"`), exit 1, cost 0. That is expected: everything before the model call has already happened.
- `control-ichiba model <run-id> <plugin> <prompt>` runs one turn on your own login, with only `<plugin>` loaded, from
  the path the run installed it at. It uses haiku, `--max-turns 1`, `--max-budget-usd 0.05`, no tools, no MCP servers,
  no user settings and no saved session. It costs about $0.001, and it adds one use of the skill and the plugin to the
  usage counts in your `~/.claude.json`. run-a-skill's **Your config only counts the use** step checks it changes no
  more than that.

## Evidence

Write every artifact to `$TMPDIR/verify-ichiba/<run-id>/evidence/<feature>/` (the run dir is the path launch printed).
`<feature>` is the feature file's name without `.md`. Cleanup keeps this folder.

- Drive the real user path: `plugin marketplace add`, `plugin install`, a session start, a typed slash command. Never
  copy plugin files into a config by hand. `--plugin-dir` is only for `model`, which loads the run's own install.
- Capture the action and the resulting state: each command with its stdout, stderr and exit code, and then a second,
  read-only view, such as `plugin list --json` after an install or the `init` inventory after a session start.
- Check side effects on disk alongside the output, such as the symlink the docs-kb hook writes into the run project.
- A Folder source loads untracked and gitignored files that never ship. Before you claim users get a change, prove it
  again from the pushed branch (`launch <run-id> nickmeehan/ichiba#<branch>`), or report that you did not.

## Cleanup

```bash
.claude/skills/verify-ichiba/control-ichiba cleanup <run-id>
```

Cleanup removes the run's `config/` (marketplace clone, plugin cache, session transcripts) and `project/`, then lists
the files that survive in `evidence/`. An empty list means the proof is gone: report that, not a pass. Every drive
exits on its own and leaves no process behind. If one hangs, stop it by the PID you started, never by name. Run
cleanup after a failed attempt too, then launch a new run id.

## Helpers

`control-ichiba` is a bash script that needs `claude` and `jq` on PATH. With no arguments it prints:

```
usage: control-ichiba launch  <run-id> [marketplace-source]
       control-ichiba doctor  <run-id>
       control-ichiba claude  <run-id> <claude arguments...>
       control-ichiba session <run-id> [prompt]
       control-ichiba model   <run-id> <plugin> <prompt>
       control-ichiba cleanup <run-id>
```
