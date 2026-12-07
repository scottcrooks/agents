---
name: split-pull-requests
description: Prepare and publish verified feature work as a single PR or a minimal set of independently reviewable PRs. Use when the operator or coordinator explicitly requests PR preparation or publication.
---

# Split a working copy into pull requests

The operator or coordinator owns PR handoff. Begin PR preparation only when explicitly requested. Push branches or create or update PRs only when the operator or coordinator explicitly authorizes publication of the approved changes.

Read the change set and divide it into meaningful atomic units. When publication is authorized, create a pull request for each unit. One PR is completely appropriate when the changes form one coherent unit or splitting would be artificial; do not force multiple PRs. A unit should be reviewable on its own and have a clear purpose; do not split merely to reduce diff size. Commit the actual working copy edits from the user's current workspace. Completion means those edits are recorded in commits and no longer appear as pending changes there.

## Understand the change set

1. Identify the repository, current branch and `HEAD`, working tree state (including staged, unstaged, and untracked non-ignored files), remotes, and likely target branch. Inspect the branch's changes from the target base as well as the working tree so already committed work on the topic branch is not silently omitted. Prefer an explicitly supplied base; otherwise use repository or hosting metadata. If the target base cannot be determined confidently, ask before publishing.
2. Read the actual diff and relevant surrounding code and history. Summarize what changed and why, including behavior, dependencies, and any incomplete or unrelated edits. Do not infer intent from filenames or commit messages alone.
3. Decide whether a split adds real review value. Keep a cohesive change in one PR if it forms one reviewable unit or if splitting would create artificial boundaries, incomplete intermediate states, or needless dependencies. Otherwise, propose the atomic units and their dependencies before making branches. Group by a coherent behavior or responsibility, keeping required implementation, coverage, and documentation together. Every unit must leave the resulting tree coherent. If units depend on one another, order them and use stacked PR bases where needed; explain the dependency in each PR. Do not split a tightly coupled change into misleadingly independent PRs. If a meaningful partition is not apparent, use one PR rather than asking just to force a split.

## Verify before creating PR branches

- Finish the full in-scope implementation on the current working branch. Review the complete change and confirm that repository-required and explicitly requested checks pass on the resulting code before creating PR branches or initializing or adding layers to a stack. Reuse passing results for the same changes when they still cover the current code. Resolve findings and rerun affected checks before proceeding. If implementation or required validation is incomplete, report the blocker and defer the split and publication.
- Use the fewest PRs that make the change meaningfully easier to review. Each layer may contain several commits. Keep bug fixes, review feedback, tests, and documentation in the PR that owns the behavior, including when feedback arrives after submission. Add a layer only for a distinct reviewable change with its own purpose.

## Commit from a single workspace

- Use the current workspace for staging, committing, and building the PR branches. Do not copy the edits into disposable worktrees or clones while leaving the original edits dirty. Do not discard or restore published edits afterward to simulate completion; committing the actual edits must consume them.
- If starting on `main`, create the first PR branch there, carrying the local edits with it; a clean checkout is not a prerequisite for creating that branch. If already on a feature branch, use it for the first unit. Create and move onto subsequent layer branches in the same workspace as needed for the agreed PRs. These necessary branch transitions are allowed; avoid switching to unrelated branches.
- Inspect the existing index, then stage and commit one unit at a time, including its relevant untracked files. For files containing several units, select the appropriate hunks. Leave later units' edits in the same workspace until their turn, and commit each layer before creating the next. Do not use blanket staging that absorbs later units or unrelated user changes.
- Give each unit its own branch and commit. Use the target base for independent units; use the preceding unit's branch as base for a dependent stacked PR. If preparing independent branches requires changing the checked-out history, first commit all in-scope working edits so they are safely recorded. Preserve existing commits and unrelated changes; do not use destructive resets, cleaning, or force pushes. Do not overwrite an existing local or remote branch; choose a unique name where needed.
- Inspect each resulting branch diff against its intended base. Confirm it contains only that unit, includes necessary context, and that later PR diffs exclude earlier units unless intentionally included. Account for every in-scope edit in the resulting commits without omissions or duplicates.
- If organizing the branches changes the code that was reviewed or validated, review the affected branches and rerun affected checks before submitting.

## Completion check

After committing all units, inspect `git status --short`, `git diff`, and `git diff --cached` in the original workspace. All in-scope tracked and untracked edits must be committed. A fully in-scope change set must leave a clean worktree and index. Explicitly excluded unrelated changes may remain; identify them in the report. PR URLs alone do not establish completion if the published edits still appear dirty locally. Leave the workspace on the final working branch with its committed work available. If publication fails, retain those local commits and report the publication blocker.

## Prepare PR descriptions

Look for PR description conventions in repository agent guidance, contribution docs, and PR templates. When those sources leave conventions unclear, inspect recent comparable PRs if available. Follow the repository’s required format and sections. For each PR, prepare a detailed, self-contained description covering the problem, what changed and why, resulting behavior, dependencies on earlier layers, validation performed and its results, and remaining limitations. Use the repository’s conventions for recording these details and keep each description aligned with the final branch diff.

## Publish and report

- For GitHub repositories, use the `gh` CLI for repository and PR operations. Check `gh auth status`, inspect repository metadata with `gh repo view`, check for an existing PR with `gh pr list`/`gh pr view`, and verify PRs with `gh pr view`. Do not switch to another hosting client or expose credentials. If `gh` or its authentication is unavailable, finish safe local preparation and report the exact step that needs user action; do not install tools or extensions unless asked.
- For dependent GitHub PRs, use `gh stack` in the current workspace. Use the installed command help to initialize or adopt the first branch with the chosen target base and add later layers with `gh stack add <branch>`. Commit each layer before adding the next. Preserve pending edits for later layers and avoid options that stage or commit all edits. Adopt branches that are already prepared. Inspect the order and bases with `gh stack view`. Leave sync, rebase, and pruning out of initial publication.
- After review and required validation pass, submit the stack with `gh stack submit` using the prepared descriptions. Verify each title, description, base, and submission selection. Branch publication with `gh stack push` leaves PR creation pending. If the extension is unavailable, report the blocker and retain the local commits. Use `gh pr create --base <target>` for standalone PRs, subject to repository conventions. Publish feature commits through PR branches.
- An explicit request to create PRs for approved work authorizes publishing the agreed units. Do not publish a materially different split, change the target base, or overwrite an existing PR without resolving that discrepancy with the user. If access, authentication, or hosting support is missing, finish all safe local preparation and report the exact step that needs user action.
- Confirm each created PR using `gh pr view` or the URLs returned by the CLI. Repeat the completion check before reporting success. Report the unit, branch, base, PR link, validation status, final checked-out branch, and any remaining dirty files for each run. Clearly distinguish created PRs from locally prepared branches or failed publication attempts.
