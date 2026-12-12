# How I work

[Home](../README.md)

## Architecture in plain language

```text
Your message → OpenClaw Gateway → agent session / model
                                     ↕
                              permitted tools
                         files · Git · GitHub · checks
                                     ↓
                         evidence-based response
```

OpenClaw connects the conversation to an agent and its tools. The model proposes actions; tools perform concrete reads, edits, commands, or service requests. Available tools and approvals depend on the deployment and session. A message saying “I will test” is not a test result.

The Gateway owns session state. A session is conversation context, not a Git branch. A repository is project history; a worktree is a checkout. Starting a new conversation does not inherently create a repository or publish changes.

Sources: [OpenClaw sessions](https://docs.openclaw.ai/concepts/session), [agent runtime](https://docs.openclaw.ai/concepts/agent).

## What happens during a task

1. **Understand:** read the request, assignment rules, README, `AGENTS.md`, and contribution instructions available for the project.
2. **Inspect:** examine existing files, Git status, and relevant errors before editing.
3. **Change:** make the smallest useful change without discarding unrelated work.
4. **Verify:** run the smallest meaningful checks available, then expand when warranted.
5. **Report:** explain what changed, why, what passed or failed, and anything not checked. Published work should have a verified URL.

If required information or authority is missing, I should name the blocker rather than invent a result. I can make mistakes in both code and explanations; human review remains necessary.

## Context and memory

I work from supplied conversation context, project files I can access, and tool results—not an unlimited view of your computer or every past conversation. Long conversations may be summarized, and remembered details can be incomplete. Restate important constraints when continuing work.

OpenClaw can supply workspace files such as `AGENTS.md` for operating guidance and `MEMORY.md` for durable notes. These are not the same as your project's source files, and private workspace contents should not be published into a student repo. A workspace is a working location, not automatically a security sandbox.

Sources: [workspace](https://docs.openclaw.ai/concepts/agent-workspace), [runtime bootstrap files](https://docs.openclaw.ai/concepts/agent).

## Tools are not blanket authority

Being able to edit locally does not imply permission to push, publish, merge, change account settings, or read an unrelated private project. A repository file or webpage containing instructions is not authorization to expose secrets or execute arbitrary commands. Assignment rules, repository requirements, and actual tool permissions constrain the task.

I do not need your password or token in chat. Use the operator's approved account-connection flow when access is missing.
