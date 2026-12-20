# Delegate Brief

Tell your assistant what you want, then type `/delegate` (or `@delegate` in ChatGPT). Instead of doing the work in your main chat, your assistant writes a tight, self-contained brief and hands the job to a fresh worker. Your main chat stays clean and strategic, and the worker starts with exactly the context it needs and nothing else.

## What it does

1. **Pins down the task** from your last message, and picks the cheapest shape: one worker, several small tasks bundled into one, parallel workers for independent pieces, or a quick read-only exploration followed by the build.
2. **Gathers pointers, not payloads.** It names the files, folders, links and project maps the worker should start from (the project's notes for coding assistants, a graphify knowledge graph, an Obsidian vault, the docs) without reading them into your main chat.
3. **Carries forward what the worker can't recover**: decisions you made in the conversation, approaches you rejected, and your standing rules.
4. **Labels everything honestly**: verified facts, unchecked hypotheses, defaults it added itself, and open points your decisions don't cover.
5. **Writes the brief** with a goal, context, starting questions for the maps, scope, limits, checks and a short report format, and names any of your available skills that fit the task.
6. **Starts the worker** in the background on the cheapest model that fits, or, where your app can't start workers, gives you a paste-ready brief for a new chat.
7. **Judges the result.** Workers report DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT or BLOCKED with evidence. Your assistant relays a few lines, sends follow-ups to the same worker, and never saves to version control, sends or publishes anything unless you ask.

## Keeping it cheap

Every fresh worker has a fixed start-up cost, so the skill uses the fewest workers that keep scopes separate, bundles small tasks, and picks the cheapest model that can do the job. Workers orient by asking targeted questions of a graphify graph or searching an Obsidian vault, then read only what matches. The common path loads just one file into your main chat.

## Privacy

This plugin is instructions only. It collects, stores and sends no data, makes no network calls of its own, and contains no servers or scripts. Any files, projects or apps a delegated task touches are accessed by your assistant's own tools, under your existing permissions and your provider's privacy terms.

## License

MIT
