# Load plugins in a session

When a user starts Claude Code in a project, every installed ichiba plugin loads. Its skills appear as
`/<plugin>:<skill>` commands, its agents appear as `<plugin>:<agent>`, and its SessionStart hooks run in that project.

## Sub-features

- `load-plugins` loads each installed plugin at its marketplace version, with source `<name>@ichiba`.
- `load-skills` lists each skill in `skills` and `slash_commands` as `<plugin>:<skill>`.
- `load-agents` lists docs-kb's agent as `docs-kb:doc-traversal`.
- `load-hook` runs docs-kb's SessionStart hook, which links `.claude/rules/docs-kb` in the project to the plugin's
  `rules/`.
- `load-command` resolves a typed `/dev-workflow:commit` to the installed skill.

## How to get to it (user POV)

- Start `claude`, or `claude -p "<prompt>"`, in any project after installing plugins.
- Type `/` inside Claude Code to see the `/<plugin>:<skill>` commands.
- Type `/agents` inside Claude Code to see `docs-kb:doc-traversal`.

## Driving it with control-ichiba

Preconditions:

- The run is at baseline and `control-ichiba doctor <run-id>` exits 0.
- `control-ichiba claude <run-id> plugin install dev-workflow@ichiba` and
  `control-ichiba claude <run-id> plugin install docs-kb@ichiba` both exit 0.
- `<run dir>/project/.claude/rules/docs-kb` does not exist yet.

`S` below is `<run dir>/evidence/session-load/session.jsonl`.

- **Start a session.** Open the run project the way a user starts Claude Code. Run
  `control-ichiba session <run-id> > S`. Exit 1, because the run has no login, and the last line is a `result` with
  `"is_error": true` and `"total_cost_usd": 0`.
- **Hook ran.** Read the hook events. Run
  `jq -c 'select(.subtype == "hook_response") | {hook_name, exit_code, outcome}' S`. It prints
  `{"hook_name":"SessionStart:startup","exit_code":0,"outcome":"success"}`.
- **Hook side effect.** Read the link the hook wrote. Run `readlink <run dir>/project/.claude/rules/docs-kb`. It prints
  `<checkout>/plugins/docs-kb/rules` for a Folder source, and `ls <run dir>/project/.claude/rules/docs-kb/` lists
  `scan-docs-index.md`.
- **Plugins loaded.** Read the init inventory. Run
  `jq -c 'select(.subtype == "init") | .plugins[] | select(.source | endswith("@ichiba"))' S`. It prints one object per
  installed plugin, with `name`, `version` equal to `marketplace.json`, `source` and `path`.
- **Skills, commands and agents.** Run
  `jq -c 'select(.subtype == "init") | {skills: [.skills[] | select(contains(":"))], agents: [.agents[] | select(contains(":"))]}' S`.
  The skills are `dev-workflow:commit`, `dev-workflow:create-pr`, `docs-kb:docs-add` and `docs-kb:docs-bootstrap`. The
  agents are `docs-kb:doc-traversal`. The same skill names are in `.slash_commands`.
- **Command resolves.** Type the command as a user would. Run
  `control-ichiba session <run-id> "/dev-workflow:commit" > <run dir>/evidence/session-load/command.jsonl`, then
  `jq -r 'select(.type == "user") | .message.content' <run dir>/evidence/session-load/command.jsonl`. It prints
  `<command-message>dev-workflow:commit</command-message>` and `<command-name>/dev-workflow:commit</command-name>`.
- **Proof.** Keep `session.jsonl` and `command.jsonl`, and save the `readlink` and `ls` output as
  `evidence/session-load/hook-link.txt`.

## Gotchas

- `hook_name` is `SessionStart:startup` and does not name the plugin, so prove the hook by its link on disk.
- The hook writes into the session's working directory: the run project, never the checkout. A session started in
  the checkout would write `.claude/rules/docs-kb` there, which ichiba's `.gitignore` hides.
- The hook re-links on every session (`ln -sfn`). Delete the link before proving the hook a second time in one run.
- A command the session cannot resolve, such as `/dev-workflow:nope`, is replayed as the plain text you typed. Only
  the `<command-name>` form proves resolution.
- `init` also lists Claude Code's built-in skills and `@builtin` plugins. Filter on `@ichiba` and on `:`.
