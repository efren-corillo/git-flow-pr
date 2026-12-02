# scripts/

## `git-flow`

Single entry point for the git-flow workflow. It wraps the native [git-flow (AVH)](https://github.com/petervanderdoes/gitflow-avh) and replaces only `finish` with a **PR-based** flow. Merging and tagging never happen locally.

```
scripts/git-flow <action> <type> [name] [extra git-flow args]
scripts/git-flow install-hooks
```

- **type:** `feature | bugfix | release | hotfix`
- **Run it by path.** Do not put `scripts/` on `PATH`. The name collides with the real `git-flow` binary. The script resolves the native one itself and skips itself.

### Actions

| Action | Behaviour |
|---|---|
| `start`, `publish`, `pull`, `track`, `diff`, `rebase`, `checkout`, `list`, `rename`, `delete` | Native: runs `git flow <type> <action> [name]` |
| `finish` | Custom: pushes the branch and opens a PR |
| `install-hooks` | Installs guard hooks that block a direct `git flow <type> finish` |
| `init`, `version`, `config` | Passed to native git-flow |

Argument order is `<action> <type>`, the reverse of native `git flow <type> <action>`. The script swaps them when delegating.

### Branches and PR targets

| Type | `start` branches from | `finish` PR target | After the PR is merged |
|---|---|---|---|
| feature | `develop` | `develop` | nothing (no release is created) |
| bugfix | `develop` | `develop` | nothing |
| release | `develop` | `master` | CI tags `verX.Y.Z`, creates the GitHub Release, opens a backport PR |
| hotfix | `master` | `master` | same as release |

Release and hotfix names are versions. `1.3.2`, `v1.3.2` and `ver1.3.2` all become `release/ver1.3.2` (or `hotfix/ver1.3.2`), and the tag is `ver1.3.2`. The PR title is `Release ver1.3.2`, which the tag workflow requires.

### Usage

```bash
# one-time per clone
scripts/git-flow install-hooks

# feature / bugfix
scripts/git-flow start feature blog-tutorial
scripts/git-flow publish feature blog-tutorial
scripts/git-flow finish feature blog-tutorial       # PR → develop

# release (from develop)
scripts/git-flow start release 1.4.0
scripts/git-flow finish release                     # PR → master; name inferred from branch

# hotfix (from master)
scripts/git-flow start hotfix 1.3.2
scripts/git-flow finish hotfix                      # PR → master

# cleanup after the PR is merged
git checkout develop && git pull origin develop
scripts/git-flow delete feature blog-tutorial
```

### Release timeline

1. `finish release|hotfix` pushes the branch and opens a PR to `master` (the script stops here).
2. You review and merge the PR on GitHub. This is the only merge to `master`.
3. [auto-tag-release.yml](../.github/workflows/auto-tag-release.yml) tags the merge commit, creates the GitHub Release and opens a backport PR `master → develop`.
4. You merge the backport PR, then delete the local branch.

### When to use `install-hooks`

`install-hooks` is **optional**. It is a safety net, not part of the normal flow.

**The problem it solves.** `scripts/git-flow finish` never merges or tags locally. The native `git flow <type> finish` does exactly that: it merges the branch, tags it, pushes `master` and `develop`, and deletes the branch, all without a PR. Native `git flow` is still installed, and nothing stops you, a teammate or a tool (an IDE plugin, shell history, muscle memory) from running `git flow feature finish x` or `git-flow release finish 1.4.0` directly. That would bypass the PR stage and push straight to `master` or `develop`.

**What it does.** It writes four hooks into the repo's hooks directory (`git rev-parse --git-path hooks`):

```
pre-flow-feature-finish
pre-flow-bugfix-finish
pre-flow-release-finish
pre-flow-hotfix-finish
```

git-flow AVH runs a `pre-flow-<type>-finish` hook before it starts finishing. A non-zero exit aborts the finish before anything is merged, tagged or pushed. Our hooks print a message pointing to `scripts/git-flow finish <type>` and exit 1. Our own `finish` never calls native `finish`, so it never triggers the hooks.

**Use it when:**

| Situation | Why |
|---|---|
| Several people or machines use the repo | One person's native `finish` can bypass review for everyone |
| You use editor or IDE git-flow integrations, GUI clients or aliases | They call native `git flow` directly |
| `master` or `develop` is not protected on GitHub | Nothing else blocks the direct push |
| You are still building the habit of using the script | It turns a mistake into an error message |

**You can skip it when:**
- You are the only user and always run `scripts/git-flow finish`.
- `master` and `develop` have branch protection that rejects direct pushes. GitHub then blocks the push at the end of a native finish. By then a local merge and tag have already happened and you must undo them by hand, so the hook still gives a cleaner failure.

**Details**
- **Per clone:** hooks live in `.git/hooks`, which git does not version. Run `scripts/git-flow install-hooks` once in each clone. A fresh clone or a new machine has no hooks until you do.
- **Safe to re-run:** it overwrites only hooks that contain the marker `# managed-by: scripts/git-flow`. A pre-existing hook that you wrote yourself is left alone and reported as skipped.
- **Remove:** delete the four files, e.g. `rm "$(git rev-parse --git-path hooks)"/pre-flow-*-finish`.
- **Bypass on purpose:** remove the hooks, or run the native `finish` from a clone where they are not installed. There is no override flag.
- **What it does not block:** plain `git merge`, `git push` and `git tag`. It only guards the native `git flow … finish` commands. Use GitHub branch protection if you need to block those as well.
- **Hooks directory:** it honours `core.hooksPath`. If your hooks live somewhere else, the hooks are written there. Also check that `gitflow.path.hooks` points at the same place. AVH reads that setting, which `git flow init` sets to the repo's hooks directory. If you change `core.hooksPath` afterwards, re-run `install-hooks` and verify that the setting matches.

**If this becomes its own project.** Each clone needs its own hook installation, so a standalone tool should:
1. Provide an `install-hooks` / `uninstall-hooks` pair and a `doctor` check that reports whether the hooks are installed and whether `gitflow.path.hooks` matches.
2. Optionally set `core.hooksPath` to a versioned directory (e.g. `.githooks/`) so hooks travel with the repo, and document that trade-off.
3. Pair the hooks with server-side branch protection, because hooks are a local convenience and not enforcement.
4. Make the hook message configurable, so each project can point to its own wrapper command.

### Environment

| Variable | Effect |
|---|---|
| `GIT_FLOW_DRYRUN=1` | `finish` prints the branch, base, title and tag without pushing or opening a PR |

### Requirements

- `git` and `git-flow` (AVH): `sudo apt install git-flow`
- `gh` (GitHub CLI), authenticated with `gh auth login`. It is only needed for `finish`.
- Repo setting **"Allow GitHub Actions to create pull requests"** enabled (for the backport PR).
