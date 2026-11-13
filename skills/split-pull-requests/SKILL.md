---
name: split-pull-requests
description: Turn a repository working copy's changes into small, coherent commits and publish one pull request per independently reviewable unit. Use when asked to split a change set into multiple PRs.
---

# Split a working copy into pull requests

Read the change set, divide it into meaningful atomic units, and create a pull request for each unit. A unit should be reviewable on its own and have a clear purpose; do not split merely to reduce diff size. Preserve the user's working copy and existing changes throughout.

## Understand the change set

1. Identify the repository, current branch and `HEAD`, working tree state (including staged, unstaged, and untracked non-ignored files), remotes, and likely target branch. Inspect the branch's changes from the target base as well as the working tree so already committed work on the topic branch is not silently omitted. Prefer an explicitly supplied base; otherwise use repository or hosting metadata. If the target base cannot be determined confidently, ask before publishing.
2. Read the actual diff and relevant surrounding code and history. Summarize what changed and why, including behavior, dependencies, and any incomplete or unrelated edits. Do not infer intent from filenames or commit messages alone.
3. Propose the atomic units and their dependencies before making branches. Group by a coherent behavior or responsibility, keeping required implementation, coverage, and documentation together. Every unit must leave the resulting tree coherent. If units depend on one another, order them and use stacked PR bases where needed; explain the dependency in each PR. Do not split a tightly coupled change into misleadingly independent PRs. If a meaningful partition is not apparent, ask a concise question with the proposed grouping.

## Build each unit safely

- Keep the source worktree, index, branch, and existing commits intact. Do not stash, reset, checkout over, clean, or amend in the user's worktree.
- Work in disposable worktrees or another isolated copy. Start from the chosen base, reconstruct the complete in-scope snapshot (including untracked non-ignored files), and separate it into the agreed units. For files containing changes from more than one unit, separate the relevant hunks carefully. Keep ignored files and unrelated user changes out of the PRs.
- Give each unit its own branch and commit. Use the target base for independent units; use the preceding unit's branch as base for a dependent stacked PR. Avoid force pushes and do not overwrite an existing local or remote branch. If a suitable name is already taken, choose a unique one.
- Inspect each resulting branch diff against its intended base. Confirm it contains only that unit, includes any necessary context, and that later units do not accidentally absorb earlier units unless intentionally stacked. Check the source worktree is still intact.
- Follow repository-specific contribution instructions and identify relevant validation. Run checks required by those instructions or explicitly requested by the user; record any unavailable or failing checks accurately. Never imply a check passed if it was not run.

## Publish and report

- For GitHub repositories, use the `gh` CLI for repository and PR operations. Check `gh auth status`, inspect repository metadata with `gh repo view`, check for an existing PR with `gh pr list`/`gh pr view`, and create or verify PRs with `gh pr create`/`gh pr view`. Do not switch to another hosting client or expose credentials. If `gh` or its authentication is unavailable, finish safe local preparation and report the exact step that needs user action; do not install tools or extensions unless asked.
- When the `gh stack` extension is available (`gh stack --help` succeeds) and the agreed units form a dependency chain, use its stack workflow in the isolated working copy: initialize the first layer with `gh stack init --base <target> <first-branch>`, add later layers with `gh stack add <branch>`, and commit each layer before adding the next. If branches have already been prepared, use the extension's documented branch-adoption form rather than rebuilding them. Inspect the order and bases with `gh stack view`, then push and create the PRs with `gh stack submit`. Review each title, description, base, and submission selection before confirming. Do not use `gh stack sync`, `gh stack rebase`, or pruning commands as part of initial publication. For independent units, use one `gh pr create --base <target>` per branch. If `gh stack` is unavailable, use `gh` plus Git to push branches and create dependent PRs with each PR's base set to its prerequisite branch. In either path, include a specific title, self-contained purpose and scope, relevant validation results, and prerequisite links or references.
- The request to create PRs authorizes publishing the agreed units. Do not publish a materially different split, change the target base, or overwrite an existing PR without resolving that discrepancy with the user. If access, authentication, or hosting support is missing, finish all safe local preparation and report the exact step that needs user action.
- Confirm each created PR using `gh pr view` or the URLs returned by the CLI. Report the unit, branch, base, PR link, and validation status for each. Clearly distinguish created PRs from locally prepared branches or failed publication attempts.
