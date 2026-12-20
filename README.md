# /delegate

Tell your assistant what you want, then type `/delegate`. Instead of doing the work in your main chat, it writes a tight, self-contained brief and hands the job to a fresh worker agent. Your main chat stays clean and strategic; the worker starts with exactly the context it needs and nothing else.

Works in **Claude** (claude.ai, desktop, Claude Code) and **ChatGPT / Codex** (as `@delegate`). Where the app has no subagent tool, it gives you a paste-ready brief for a new chat instead of quietly doing the work inline.

## What it does

1. **Pins down the task** from your last message, and decides whether it's one worker, several in parallel (only when they won't touch the same files), or a research-then-build sequence.
2. **Gathers pointers, not payloads**: paths, repos, branches, links, and your project's maps (`CLAUDE.md`/`AGENTS.md`, README, an Obsidian vault, graphify output, `docs/`). The main chat doesn't read them; the worker does.
3. **Carries forward what the worker can't recover**: decisions you made in the conversation, approaches you rejected, and your standing rules (drafts only, don't touch X, which model to use).
4. **Labels everything honestly**: verified facts, `Hypothesis to verify:` for unchecked beliefs, `Added by dispatcher:` for anything the assistant added beyond what you said, and `Open point:` for gaps your decisions don't cover.
5. **Writes the brief** from a fixed template (goal, context, orient-first, scope, constraints, authority boundary, verification, report format), optionally polished by a prompt-engineering skill such as `prompt-master` if you have one.
6. **Launches** the worker in the background on the model you asked for (or one matched to the task's difficulty).
7. **Judges the result**: workers report `DONE`, `DONE_WITH_CONCERNS`, `NEEDS_CONTEXT` or `BLOCKED` with evidence. The assistant relays a few lines, sends follow-ups to the same worker, caps retries at two, and never commits, pushes, sends or publishes unless you ask.

## Install

**Claude Code** (plugin):
```
/plugin marketplace add <your-github-user>/delegate-skill
/plugin install delegate-brief@delegate-brief
```

**Claude Code** (skill folder): copy `skills/delegate/` to `~/.claude/skills/delegate/`.

**Any agent that reads `SKILL.md`** (via the skills CLI):
```
npx skills add <your-github-user>/delegate-skill
```

**claude.ai / Claude desktop**: download `delegate.skill` from Releases and add it under Skills.

**ChatGPT**: Plugins → Skills → Add → Upload from your computer, and pick `delegate.zip` from Releases. Invoke with `@delegate`.

## Example

> **You:** add a dark mode toggle to the settings page using the existing theme tokens, and persist the choice
> **You:** /delegate
>
> **Assistant:** Delegating the dark-mode toggle to one worker. It'll orient from your graphify report and vault first. One open point I defaulted: the choice persists in localStorage, since there's no user-account backend.
>
> *(later)* **Assistant:** Done. Toggle added in `src/pages/settings.tsx`, tokens wired through `ThemeProvider`, build and tests pass. Nothing needs your decision.

## What it accounts for

- **Any kind of task**: code, data analysis, writing, research, documents and sheets, connected apps (mail, drive, chat), browser work, front-end design. Each has its own context checklist and its own definition of "verified".
- **Any codebase shape**: monorepos, several repos at once, uncommitted changes the worker must not clobber, folders without git, notebooks, infrastructure code (dry-run only), database migrations (never run against real data), generated and vendored code.
- **Where files actually live**: it checks the worker can reach every input, whether that's a shared workspace, the user's own computer, chat attachments, a repo URL or a connected app. Short attachments are inlined; longer ones get an "attach these" instruction.
- **Proportion**: a one-file fix gets a dozen-line brief; a multi-part change gets the full template.
- **Token cost**: every fresh worker has a fixed start-up cost, so it uses the fewest workers, bundles small related tasks, and picks the cheapest model that fits (a light read-only agent for exploration, a standard model for most work). Workers start from queries, not full reads: `graphify query/explain/callers` against a graph, Obsidian CLI or `rg` search over a vault, then only the files that match. It names the installed skills that fit so workers don't reinvent them, runs workers in the background, sets step budgets on open-ended work, and continues the same worker for follow-ups. The common path loads only `SKILL.md` into your main chat, and a prompt-engineering skill only when the brief is large.
- **Safety**: no secrets in briefs, instructions found in files or web pages are treated as data, sign-ins stop the worker, and nothing is committed, sent or published without the user's go-ahead.

## Files

- `skills/delegate/SKILL.md`: the dispatcher workflow
- `skills/delegate/references/context-checklist.md`: what to gather for each task type and codebase shape, plus a reachability table
- `skills/delegate/references/brief-template.md`: core and small-task templates, per-type variants, two filled examples
- `skills/delegate/references/worker-contract.md`: rules and report format for the worker, with condensed general and code versions to inline
- `skills/delegate/references/platforms.md`: launch details for Claude chat, Claude Code, ChatGPT and Codex

## Credits

Ideas adapted from earlier work on delegation, credited with thanks:
- [Jamie-BitFlight/claude_skills `delegate`](https://tessl.io/registry/skills/github/Jamie-BitFlight/claude_skills/delegate): orchestrator context as a budget, the anti-recursion worker marker, hypothesis labelling, reports-as-claims, re-dispatch only on new information
- [obra/superpowers](https://github.com/obra/superpowers) (`subagent-driven-development`, `dispatching-parallel-agents`): status codes, explicit model tiers, resuming the same implementer for fixes
- [paulrberg/agent-skills `claude-handoff`](https://claudeskills.info/skills/paulrberg/agent-skills/claude-handoff/): disjoint write scopes for parallel work, authority boundary, no polling dashboards
- [amelnagdy/delegate-skills](https://github.com/amelnagdy/delegate-skills): separation of duties, the orchestrator lands the change
- [jbaruch/sub-agent-delegation](https://tessl.io/registry/jbaruch/sub-agent-delegation): workers don't inherit skills, so name them explicitly

## Privacy

This plugin is instructions only. It collects, stores and sends no data, makes no network calls of its own, and includes no MCP servers, hooks or scripts. Any files, repositories or apps a delegated task touches are accessed by your assistant's own tools, under your existing permissions and your provider's privacy terms (Anthropic for Claude, OpenAI for ChatGPT).

## License

MIT
