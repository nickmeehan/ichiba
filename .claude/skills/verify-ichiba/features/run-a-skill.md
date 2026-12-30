# Run a plugin skill

Typing `/<plugin>:<skill>` hands that skill's `SKILL.md` body to the model, along with any text typed after the
command, and the model follows it.

## Sub-features

- `skill-body` gives the model the installed `SKILL.md` body.
- `skill-args` passes the text after the command to the model with the body.

## How to get to it (user POV)

- Type `/<plugin>:<skill>` inside Claude Code, optionally followed by text, such as `/dev-workflow:commit`.
- Run `claude -p "/<plugin>:<skill> <text>"` in a terminal.
- Ask in plain words, such as "commit my changes", and let the model pick the skill from its description.

## Driving it with control-ichiba

Preconditions:

- `control-ichiba doctor <run-id>` exits 0 and prints `model drives: your login is available`.
- `control-ichiba claude <run-id> plugin install dev-workflow@ichiba` exits 0.

`M` below is `<run dir>/evidence/run-a-skill/commit.jsonl`.

- **Ask for text only the body holds.** Invoke the skill with instructions that need its body. Run
  `control-ichiba model <run-id> dev-workflow "/dev-workflow:commit Do not run anything. Reply with only the exact markdown heading of the section that lists commit types." > M`.
  Exit 0.
- **Answer came from the body.** Read the result. Run `jq -r 'select(.type == "result") | .result' M`. It prints
  `### Types`, the heading in `plugins/dev-workflow/skills/commit/SKILL.md`.
- **Arguments arrived.** Read the replayed prompt. Run `jq -r 'select(.type == "user") | .message.content' M`. It shows
  `<command-name>/dev-workflow:commit</command-name>` and `<command-args>Do not run anything. ...</command-args>`.
- **Only the run's install loaded.** Read the init inventory. Run
  `jq -c 'select(.subtype == "init") | [.plugins[] | select(.path != "builtin") | {name, path}]' M`. It prints only
  `dev-workflow`, at the `readFromFolder` (Folder source) or `installPath` that
  `control-ichiba claude <run-id> plugin list --json` shows for `dev-workflow@ichiba`.
- **Your config only counts the use.** Look for what the turn left in your own config.
  `ls ~/.claude/projects | grep verify-ichiba-` and
  `grep -l -e verify-ichiba/ -e @inline ~/.claude/settings.json ~/.claude/plugins/*.json` print nothing, and
  `grep -c verify-ichiba/ ~/.claude.json` prints `0`: no saved session, plugin, setting or project entry.
- **Another skill.** Repeat with a heading that is unique to that skill. `grep -n '^#' plugins/<plugin>/skills/<skill>/SKILL.md`
  lists the headings. Ask for one by its role, not its words.
- **Proof.** Keep `M`, and save `jq -c 'select(.type == "result") | {result, total_cost_usd}' M` as
  `evidence/run-a-skill/result.json`.

## Gotchas

- This is the one drive that uses your own login, because the run config has none. It loads no user settings, MCP
  servers or other plugins, and saves no session. It still writes to your `~/.claude.json`: one more use of the skill
  under `skillUsage`, and of `<plugin>@inline` under `pluginUsage`.
- It loads the plugin with `--plugin-dir`, using the run's install path. So it proves that the installed files reach
  the model, not that settings enable the plugin. `session-load` proves enablement, at no cost.
- One turn with no tools proves the body arrives. It does not drive what a skill does: commit makes a git commit,
  docs-bootstrap asks questions and writes files, and audit-lightning-lesson fetches maven.com. Those need tools and
  several turns, and they are out of this map.
- Asking in plain words needs the model to pick the skill itself, and `model` gives it no tools to do that. That entry
  point has no recipe.
- Haiku can paraphrase. Ask for exact text and assert on it.
