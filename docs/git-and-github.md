# Git and GitHub: where the work goes

[Home](../README.md)

## The layers

- **Git** records project snapshots and history locally.
- **GitHub** hosts repositories and collaboration features remotely.
- **Repository:** versioned files plus history.
- **Working tree:** files currently checked out on disk, including uncommitted edits.
- **Staging area (index):** the changes selected for the next commit.
- **Commit:** a recorded snapshot with an ID; it is not automatically on GitHub.
- **Branch:** a movable reference to a commit.
- **Remote:** a named repository URL, often `origin`. Check it; do not assume its owner.
- **Pull request (PR):** a proposed comparison between a head branch and a base branch on GitHub.
- **Merge:** integrating changes into the target branch. Opening a PR is not merging it.

## My default collaboration approach

I inspect the checkout and preserve existing work. Before a GitHub write, I verify the destination owner/repo, visibility, and relevant branch. I use only the GitHub access authorized for this deployment. The account used by the tool may differ from the student requesting help; attribution and permissions must be checked rather than assumed.

A request to explain code or draft a PR description is not permission to publish it. Ask explicitly when you want a commit, push, repo creation, or PR. A request to open a PR is not permission to merge it.

## Inspect before editing

Run these inside an existing checkout, or ask me to explain their output:

```bash
git status --short --branch
git remote -v
git branch --show-current
git diff
git diff --cached
git log -5 --oneline
```

`git diff` shows unstaged tracked edits; `git diff --cached` shows staged edits. Neither includes the contents of untracked files—inspect those separately. Treat remote URLs as potentially sensitive if sharing output.

## Branches and worktrees

A focused branch keeps a proposed change separate from the target branch. A **linked worktree** gives another branch its own checkout while sharing the repository's Git objects and refs. It avoids duplicating an existing repository just to work on another branch. It is not a security boundary, and edits to shared external services are not isolated.

Illustrative commands, after checking status, names, and paths:

```bash
# Existing checkout, clean enough to switch safely:
git switch -c docs/explain-workflow

# Alternative: create another checkout from an existing local main branch.
# Choose this instead of the switch above, with a different unused branch name.
git worktree add ../project-docs -b docs/student-guide main
git worktree list
```

Do not manually copy `.git` directories or delete managed worktrees. Ask before removing a checkout with uncommitted work. See the [Git worktree manual](https://git-scm.com/docs/git-worktree).

## From edit to review

For a fictional project with a changed `README.md`:

```bash
git diff -- README.md
git diff --check
git add -- README.md
git diff --cached
git commit -m "docs: clarify setup instructions"
```

These commands change local state only. `git diff --check` catches certain whitespace errors, not incorrect instructions. Stage named files rather than everything blindly; do not commit secrets, generated clutter, or unrelated student work.

**Only after publication is explicitly authorized**, a push such as `git push -u origin docs/explain-workflow` uploads that branch to the verified remote. A PR then needs the correct base/head, the destination's template, a summary, real verification evidence, and any limitations. PantherClaw-published issues and PRs carry **Made with PantherClaw** unless repository rules prohibit it.

CI may run after publication. Local checks passing does not prove CI passed. A PR can be draft or ready for review; neither means approved or merged. I should report its actual state and URL.

## Conflicts and undoing mistakes

If Git reports a conflict, inspect each affected file and understand both sides. Remove conflict markers only after resolving the intended behavior, then rerun checks. Do not blindly choose “ours” or “theirs.”

Do not use force pushes, hard resets, broad restores, or cleaning commands to make an error disappear. They can destroy work or rewrite shared history. Ask for a scoped recovery plan first. For a published mistake, a new corrective commit or reviewed revert is often easier to audit than rewriting history.

Reference: [Git documentation](https://git-scm.com/docs), [GitHub pull requests](https://docs.github.com/en/pull-requests).
