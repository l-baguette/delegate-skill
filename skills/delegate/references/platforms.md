# Launch paths and cost levers by platform

Check which tools you actually have; don't assume from the product name.

## What a worker costs

- **Fresh worker**: pays its own system prompt and tool definitions before doing anything. Measurements put a default Claude Code background worker at roughly 10k tokens of start-up input, and more with large CLAUDE.md files or many MCP tools. Tool definitions are most of that. Parallel workers multiply it linearly, because each pays its own cache creation.
- **Foreground vs background**: in Claude Code, background workers load fewer tools and start measurably lighter (about 40% less in one measurement). Use background unless your next step needs the result.
- **Explore agent**: read-only, starts lighter than general-purpose, and suits investigation. Pair it with the cheapest model.
- **Fork**: copies the conversation and its prompt cache. The start-up cost grows with the conversation, but cached tokens are billed at a fraction of normal input, and several forks launched together share the cached prefix. Fork early, when the task depends on the conversation; otherwise use a fresh worker.
- **Follow-ups**: continuing the same worker reuses its context. Its cache typically lasts a few minutes, so quick follow-ups are cheapest.

## Claude (claude.ai, desktop, mobile)

- **With an `Agent`/Task tool**: launch a `general-purpose` worker (or `Explore` for read-only work, if offered) with the brief. Set `model` explicitly and run in the background.
- **Continuing**: use the follow-up tool (e.g. `SendMessage` to the worker's ID) instead of starting a new worker.
- **What the worker shares**: usually the same cloud workspace files and connectors. Usually not the user's chat attachments (pass their workspace path if they have one), and not this conversation.
- **The user's computer**: reachable only through device tools, if present. Otherwise the user attaches files, or the work moves to Claude Code on that machine.
- **Workers can't start workers here**, which the contract forbids anyway.
- **Without an Agent tool**: use the paste-ready fallback.

## Claude Code

- **Agent types**: `subagent_type: general-purpose`, `Explore` for read-only search, a project agent from `.claude/agents/` whose description fits, or `fork` to inherit the conversation and its cache.
- **Settings**: set `model` per launch. Project agent files can also set `model`, `tools` (fewer tools means a cheaper start), `maxTurns` (caps runaway work) and `skills` (preloads named skills).
- **Inheritance**: workers inherit CLAUDE.md, tools and MCP servers. They don't inherit the conversation (unless forked), the parent's system prompt, or skills unless named.
- **Parallel edits**: use `isolation: worktree`, or one git worktree per worker, when parallel workers edit the same repo.
- **User-level settings that cut cost** (mention only if the user asks how to make delegation cheaper):
  - `CLAUDE_CODE_SUBAGENT_MODEL` sets a default worker model. It overrides per-agent choices, so check it if model routing seems ignored.
  - Turning on tool search (`ENABLE_TOOL_SEARCH`) loads tool definitions on demand and roughly halved a default worker's start-up cost in one measurement.
  - Keeping CLAUDE.md short helps, since every worker loads it.
  - A graphify install (`graphify claude install`) makes agents query the graph before grepping.

## ChatGPT

- Skills are invoked with `@delegate`.
- A regular ChatGPT chat has no subagent tool, so use the fallback: put the brief in the reply as one copyable block, and say where to paste it (a new chat, or a Codex task for code in a repo), which model to choose, and which files to attach.
- A new ChatGPT chat can't see this chat's files. Inline short attachments; for long ones, name the files the user should attach, or use links and repo URLs.
- If the session offers an agent or task tool, use it as in Claude.

## Codex (CLI, IDE, cloud)

- Launch one task per brief, with the repo and branch set. Use subagents or parallel tasks only for independent work.
- Codex reads `AGENTS.md`; name it under "Orient first". graphify installs its query-first guidance there via `graphify codex install`.
- Cloud tasks return a diff or PR for review. Keep "don't push or merge" in the authority boundary unless the user asked otherwise.

## Fallback brief formatting

```
**New chat brief: [short task name]**
Paste this into [a new chat / Claude Code in <repo path> / a Codex task on <repo>@<branch>].
Model: [suggested model]. Attach: [files, if any].

[full brief, including the condensed contract]
```

Then add one line saying you'll review the worker's report if the user brings it back here.
