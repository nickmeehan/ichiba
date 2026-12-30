# ichiba verification map

This directory is the maintained source for verifying what an ichiba user does: add the marketplace, install its
plugins, and use their skills, agents and hooks. Read this index before driving a run, then use the matching feature
file as the recipe.

## Baseline preconditions

- Launch a run from the repo root with `.claude/skills/verify-ichiba/control-ichiba launch <run-id>`. It prints
  `ready: <run dir>`, which is `$TMPDIR/verify-ichiba/<run-id>`.
- Run `.claude/skills/verify-ichiba/control-ichiba doctor <run-id>` and require exit 0, a `source` of `directory` with
  `path` set to this checkout (or `github` with the `ref` you launched), and `✔ Validation passed`.
- Each run starts with the `ichiba` marketplace added and no ichiba plugin installed.
- Never drive a run that this verification did not launch, and never run `claude plugin` against your own config.

## Driving conventions

- Start every recipe from the baseline state unless its preconditions say otherwise.
- Run every `claude` command through `control-ichiba claude <run-id> ...`, sessions through `control-ichiba session`,
  and model turns through `control-ichiba model`. `control-ichiba` below means `.claude/skills/verify-ichiba/control-ichiba`.
- Treat every command as literal. Keep quoted names and flags unchanged.
- Assert on `--json` output and on stream-json lines with `jq`, not on the human-readable text, which can change.
- Expected values come from the checkout: versions from `.claude-plugin/marketplace.json` and
  `plugins/<name>/.claude-plugin/plugin.json`, skills from the folder names under `plugins/<name>/skills/`.
- fabro is vendored from nickmeehan/dark-factory. Verify that it installs and loads, but its fixes belong upstream.

## Proof and skip reporting

- Capture the user action and the resulting state, not only the final output.
- CLI proof includes the command, stdout, stderr and exit code.
- An install or a removal is proven by a second, read-only view: `plugin list --json` or `plugin marketplace list --json`.
- A hook is proven by its side effect on disk in the run project, not by `hook_response` alone.
- Record the feature ID, the entry point used, the run id and the doctor's `revision:` line with every artifact.
- Report an unreachable path with the attempted command and the unmet precondition: no login for `model`, or no SSH
  access to GitHub for a branch launch.
- Entry points typed inside Claude Code (`/plugin ...`, the `/plugin` browser, `/agents`), trusting a project's
  `extraKnownMarketplaces` or `enabledPlugins`, and asking in plain words have no recipe here. Report them as not
  driven. Never report a skipped entry point as verified through a different path.
- Do not report a Folder-source pass as what users get. That claim needs a run launched from the pushed branch.

## Feature entry contract

Each feature file starts with an H1 title and one paragraph describing the user-visible behavior. It then uses exactly
four H2 sections in this order.

1. `Sub-features` lists short IDs with one line for each behavior.
2. `How to get to it (user POV)` lists every user entry point.
3. `Driving it with control-ichiba` starts with `Preconditions:` and uses labeled bullets that pair each user action
   with an exact command and observable result.
4. `Gotchas` lists traps that can waste or invalidate a verification run.

Keep implementation details out of the map. Name only user paths, stable handles, required state, commands, and
observable proof.

## Features

- [Add the marketplace](./add-marketplace.md) covers adding ichiba from a folder or a GitHub branch, listing, updating
  and removing it.
- [Install a plugin](./install-plugin.md) covers install, its version and inventory, an unknown name, and uninstall.
- [Load plugins in a session](./session-load.md) covers plugins, skills, agents and slash commands appearing at session
  start, and the docs-kb SessionStart hook. It needs no login.
- [Run a plugin skill](./run-a-skill.md) covers a typed `/<plugin>:<skill>` handing its body to the model. It needs your
  login.
