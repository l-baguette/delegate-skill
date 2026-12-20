# Starting a worker in each app

Go by what you can actually do in this session, not by the product's name.

## What a worker costs

- **A fresh worker** pays for its own system prompt and tool descriptions before doing anything. Measurements put a typical fresh worker at around ten thousand tokens of start-up input, more when the project has long instruction files or many connected tools, and most of that is tool descriptions. Several workers cost several times as much.
- **A background worker** usually gets fewer tools and starts lighter than one the main chat waits on.
- **A read-only exploring worker**, where offered, starts lighter than a general one and suits investigation. Pair it with the cheapest model.
- **A worker that copies the conversation**, where offered, starts with the conversation and its cached prefix. Its start-up cost grows with the conversation, but cached input is billed at a fraction of the normal rate, and several such workers started together share the cache. Use it early, and only when the task depends on what was discussed.
- **Follow-ups to the same worker** reuse its context, and its cache typically lasts a few minutes, so quick follow-ups are cheapest.

## Claude (web, desktop, mobile)

- If you can start workers, start a general worker (or a read-only exploring worker, if offered) with the brief. Choose the model explicitly and run it in the background.
- Continue a finished worker by sending it a follow-up instead of starting a new one.
- A worker here usually shares the same workspace files and connected apps, but not the user's chat attachments (pass their workspace location if they have one) and not this conversation.
- Files that exist only on the user's own computer are reachable only if this session has access to that computer. Otherwise the user attaches them, or the work moves to a coding assistant running on that computer.
- Workers here can't start workers of their own, which the contract forbids anyway.
- If you can't start workers, use the paste-ready fallback.

## Claude's coding assistant

- Start a general worker, a read-only exploring worker for investigation, a project-specific worker whose description fits the task, or a worker that copies the conversation when the task depends on it.
- Choose the model for each worker. Project-specific workers can also be limited to fewer tools (a cheaper start), a maximum number of steps, and preloaded skills.
- Workers read the project's instruction files and connected tools automatically. They don't get the conversation (unless copied), the main chat's instructions, or skills unless named. Name the skills they need and where they live.
- When parallel workers edit the same project, give each its own working copy.
- Only if the user asks how to make delegation cheaper: a default worker model can be set once for all workers; loading tool descriptions on demand roughly halved a default worker's start-up cost in one measurement; short project instruction files help because every worker reads them; and graphify can set the assistant up to ask the graph before searching.

## ChatGPT

- The skill is called with @delegate.
- A regular ChatGPT chat can't start workers, so use the fallback: put the brief in your reply as one copyable block, and say where to paste it (a new chat, or a Codex task for code in a project), which model to choose, and which files to attach.
- A new chat can't see this chat's files. Copy in short attachments word for word; for long ones, name the files the user should attach, or use links.
- If the session can start workers, use it as above.

## Codex

- Start one task per brief, with the project and branch set. Run tasks in parallel only for independent work.
- Codex reads the project's instruction file for coding assistants; name it under "Orient first".
- Cloud tasks come back as a proposed change for review. Keep "don't publish or merge" in the limits unless the user asked otherwise.

## Fallback brief format

```
New chat brief: [short task name]
Paste this into [a new chat / a coding assistant session in the project / a Codex task].
Model: [suggested model]. Attach: [files, if any].

[full brief, including the contract]
```

Then add one line saying you'll review the worker's report if the user brings it back here.
