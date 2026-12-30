# Add the marketplace

Adding the marketplace makes ichiba's plugins installable. A user points Claude Code at the repo, sees `ichiba` among
their marketplaces, refreshes it from its source, and can remove it again together with every plugin it installed.

## Sub-features

- `market-add` adds `ichiba` from a local folder.
- `market-add-github` adds `ichiba` from a GitHub branch, as users do.
- `market-list` lists `ichiba` with its source.
- `market-update` refreshes `ichiba` from its source.
- `market-remove` removes `ichiba` and uninstalls its plugins.

## How to get to it (user POV)

- Run `claude plugin marketplace add nickmeehan/ichiba` in a terminal, as the README says.
- Type `/plugin marketplace add nickmeehan/ichiba` inside Claude Code.
- Trust a project whose `.claude/settings.json` declares ichiba under `extraKnownMarketplaces`, as ichiba's own does.
- Run `claude plugin marketplace list`, `claude plugin marketplace update ichiba` or
  `claude plugin marketplace remove ichiba`.

## Driving it with control-ichiba

Preconditions:

- No run exists yet under the run id you pick.
- For `market-add-github`, the branch is pushed to nickmeehan/ichiba and `ssh -T git@github.com` authenticates.

- **Add from the checkout.** Launch a run. Run `control-ichiba launch <run-id>`. It prints
  `✔ Successfully added marketplace: ichiba (declared in user settings)` and `ready: <run dir>`, exit 0.
- **List.** Read the marketplaces back. Run `control-ichiba claude <run-id> plugin marketplace list --json`. The result
  holds one object with `"name": "ichiba"`, `"source": "directory"` and `"path"` set to this checkout.
- **Update.** Refresh the marketplace. Run `control-ichiba claude <run-id> plugin marketplace update ichiba`. It prints
  `Validating local marketplace` and `✔ Successfully updated marketplace: ichiba`, exit 0.
- **Remove.** Install a plugin, then remove the marketplace. Run
  `control-ichiba claude <run-id> plugin install dev-workflow@ichiba`, then
  `control-ichiba claude <run-id> plugin marketplace remove ichiba`. It prints `✔ Successfully removed marketplace:
  ichiba`, then an `Also uninstalled` line above `dev-workflow@ichiba`, exit 0.
- **Confirm removal.** Read both lists back. `control-ichiba claude <run-id> plugin marketplace list --json` prints `[]`,
  and `control-ichiba claude <run-id> plugin list --json | jq '[.[] | select(.id | endswith("@ichiba"))]'` prints `[]`.
- **Add from GitHub.** Launch a second run from the pushed branch. Run
  `control-ichiba launch <run-id-2> nickmeehan/ichiba#<branch>`. It prints
  `Cloning repository (timeout: 120s): git@github.com:nickmeehan/ichiba.git (ref: <branch>)` and
  `✔ Successfully added marketplace: ichiba`. `control-ichiba doctor <run-id-2>` shows `"source":"github"`,
  `"repo":"nickmeehan/ichiba"`, `"ref":"<branch>"` and a `revision:` equal to the branch's pushed head.
- **Proof.** Save each command's output and exit code, plus the list JSON before and after the removal, under
  `evidence/add-marketplace/`.

## Gotchas

- `file://` URLs are refused with `Invalid marketplace source format`. Use the checkout path or `owner/repo#ref`.
- `owner/repo` with no `#ref` clones the default branch, which is `main`, not your change.
- The GitHub source clones over SSH. Without network access or a GitHub SSH key, report `market-add-github` as
  unverified.
- Removing a marketplace also deletes its plugins' saved options and data. Do it only in a run.
- The output says `declared in user settings`. That means the run's `config/settings.json`, not yours.
