# Install a plugin

Installing a plugin from ichiba adds it to the user's plugins, enabled, at the version the marketplace lists. The user
can inspect what it brings, gets a clear refusal for a name the marketplace does not list, and can uninstall it.

## Sub-features

- `install-ok` installs a listed plugin, enabled, at its marketplace version.
- `install-versions` the installed version equals both `plugin.json` and the `marketplace.json` entry.
- `install-details` shows the plugin's skills, agents and hooks.
- `install-unknown` refuses a plugin name the marketplace does not list.
- `uninstall` removes an installed plugin.

## How to get to it (user POV)

- Run `claude plugin install <name>@ichiba` in a terminal.
- Type `/plugin install <name>@ichiba` inside Claude Code, or pick the plugin from the `/plugin` browser.
- Trust a project whose `.claude/settings.json` sets `"<name>@ichiba": true` under `enabledPlugins`.
- Run `claude plugin details <name>@ichiba` and `claude plugin uninstall <name>@ichiba`.

## Driving it with control-ichiba

Preconditions:

- The run is at baseline and `control-ichiba doctor <run-id>` exits 0.
- `<name>` is not installed in the run yet.

The recipe below uses `docs-kb`, the plugin with a skill, an agent and a hook. Swap in any folder name under `plugins/`.

- **Install.** Install the plugin. Run `control-ichiba claude <run-id> plugin install docs-kb@ichiba`. It prints
  `✔ Successfully installed plugin: docs-kb@ichiba (scope: user)`, exit 0.
- **Read it back.** List installed plugins. Run
  `control-ichiba claude <run-id> plugin list --json | jq '.[] | select(.id == "docs-kb@ichiba")'`. It shows
  `"enabled": true`, `"scope": "user"` and a `"version"`. From a Folder source it also shows `"readFromFolder"` set to
  `<checkout>/plugins/docs-kb`.
- **Versions agree.** Compare with the checkout. Run
  `jq -r '.plugins[] | select(.name == "docs-kb") | .version' .claude-plugin/marketplace.json` and
  `jq -r .version plugins/docs-kb/.claude-plugin/plugin.json`. Both print the listed `version`.
- **Details.** Show the inventory. Run `control-ichiba claude <run-id> plugin details docs-kb@ichiba`. It prints
  `Skills (2)  docs-add, docs-bootstrap`, `Agents (1)  doc-traversal` and `Hooks (1)  SessionStart`. The skills match the
  folders under `plugins/docs-kb/skills/`.
- **Unknown name.** Install a plugin the marketplace lacks. Run `control-ichiba claude <run-id> plugin install
  nope@ichiba`. Exit 1, with `Plugin "nope" not found in marketplace "ichiba"`.
- **Uninstall.** Remove the plugin. Run `control-ichiba claude <run-id> plugin uninstall docs-kb@ichiba`. It prints
  `✔ Successfully uninstalled plugin: docs-kb (scope: user)`, and the read-back from the second step then prints nothing.
- **Proof.** Save each command's output and exit code, plus the `plugin list --json` before and after, under
  `evidence/install-plugin/`.

## Gotchas

- hygge-cache prints `6 userConfig options not yet set` on install. The install still succeeds, exit 0.
- hygge-cache is a hooks module (`hooks/hooks.json` names `./register.ts`), so `plugin details` reports `Hooks (0)`. Its
  hooks are listed by `claude plugin validate plugins/hygge-cache` as `./register.ts hooks: session.start, ...`.
- From a Folder source, sessions load the plugin from the checkout (`readFromFolder`), so edits show without a
  reinstall. That is not what a GitHub install does. Re-prove from a branch launch before claiming a fix ships.
- `plugin list --json` also lists Claude Code's `@builtin` plugins. Always filter on the `@ichiba` id.
