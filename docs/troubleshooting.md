# Troubleshooting and glossary

[Home](../README.md)

## “You changed it, but I cannot see it on GitHub.”

Ask where the change exists: local file, local commit, remote branch, or PR? Check the repo URL and branch. A local edit or commit is not automatically uploaded; a pushed branch is not automatically merged into the default branch.

## “The PR exists, but the site or app has not changed.”

A PR proposes changes. Check whether it is merged, then check the deployment workflow and environment separately. Merged does not necessarily mean deployed.

## “It worked locally but CI failed.”

Compare the exact commit, command, dependency versions, operating system, environment variables, and available services. Read the failing log rather than rerunning blindly. Share only a sanitized relevant excerpt.

## “Permission denied” or “repository not found.”

Check the exact owner/repo, effective account, repository visibility, and allowed access. “Not found” can mean missing or inaccessible. Ask the operator to verify scoped access; do not send credentials in chat or bypass tool policy.

## “Git says I have local changes or a conflict.”

Stop before destructive cleanup. Inspect `git status`, the diff, and relevant files. Preserve your edits and decide how to integrate both versions. Ask for help with the exact sanitized message.

## “You forgot something from earlier.”

Restate the constraint and link the relevant file or prior result. Session context and memory are limited; critical requirements should be written in project documentation rather than left only in chat.

## “Can you prove the fix works?”

Ask for the test command, result, and tested commit or current working-tree state. Reading code is not executing it. One passing test is evidence about that case, not proof of every behavior.

## Quick glossary

- **Gateway:** OpenClaw service connecting sessions and tools.
- **Agent:** model-driven assistant working within instructions and permissions.
- **Session:** conversation state and context.
- **Workspace:** working location for agent files; not automatically a sandbox.
- **Worktree:** repository checkout; linked worktrees share Git history.
- **Diff:** comparison showing changes.
- **SHA/commit ID:** identifier for a particular Git commit.
- **Base/head:** target branch and proposed source branch of a PR.
- **CI:** automated checks triggered by repository events.
- **Deployment:** release of a version to an execution/hosting environment.
