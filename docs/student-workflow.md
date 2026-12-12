# A worked collaboration

[Home](../README.md)

This is an illustrative workflow, not a claim that a particular test was executed.

## 1. Supply the task and boundaries

> In my existing repo, help fix a typo in the setup instructions. AI help is allowed for documentation. Preserve other edits. Work locally first; do not push or open a PR.

Give a repo or project location and the relevant instructions. For debugging, also include the exact error, expected result, and minimal reproduction without secrets.

## 2. Inspect and agree on scope

I read the project instructions and README, inspect Git status, and identify the relevant text. If there are unrelated edits, I leave them alone. If the request conflicts with the assignment's rules, we switch to permitted help rather than producing disallowed submission material.

## 3. Make a focused edit

For this example I correct only the typo, then show the diff. A larger bug fix should explain the cause and why the changed behavior addresses it—not merely suppress the error.

## 4. Check the result

For documentation, useful checks include local links, whitespace, code-fence syntax, and whether commands match the project. If a command claims to work, actually running it in an appropriate environment is stronger evidence than proofreading it.

For code, use the repository's documented test/lint/build commands. A unit test, integration test, and manual check answer different questions. If dependencies, access, or hardware are missing, report that limitation. Never convert “not run” into “passed.”

## 5. Read the handoff

A good result includes:

- Changed files and a short explanation.
- Commands actually run and their outcomes.
- Untested behavior and remaining risks.
- Whether work is uncommitted, committed locally, pushed, in a draft/ready PR, or merged.
- A verified URL and branch/commit if published.

## 6. Publish only when requested

> Publish these documentation changes as a draft PR to `OWNER/REPO`, targeting `main`. Do not merge.

I verify the destination, visibility, branch, template, and permissions first. If publishing is blocked, I should preserve local work and state the smallest next step, not claim success.

## Before submitting your own assignment

- Can you explain the changed lines and the reason for them?
- Have you reviewed the diff and reproduced the important checks?
- Does the work satisfy the rubric and AI-use rules?
- Have you disclosed assistance as required by the instructor?
- Are secrets, private records, and unrelated files excluded?

AI assistance does not transfer responsibility for understanding or submission to the assistant.
