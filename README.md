# /delegate

Tell your assistant what you want, then type `/delegate`. Instead of doing the work in your main chat, it writes a tight, self-contained brief and hands the job to a fresh worker agent. Your main chat stays clean and strategic; the worker starts with exactly the context it needs and nothing else.

Works in **Claude** (claude.ai, desktop, Claude Code) and **ChatGPT / Codex** (as `@delegate`). Where the app can't start workers, it gives you a paste-ready brief for a new chat instead of quietly doing the work inline.

The plugin lives in [`plugins/delegate-brief/`](plugins/delegate-brief/); its [README](plugins/delegate-brief/README.md) explains what it does.

## Install

**Claude directory**: search for "Delegate Brief" once it's listed.

**Claude Code**:
```
/plugin marketplace add l-baguette/delegate-skill
/plugin install delegate-brief@delegate-brief
```

**ChatGPT / Codex**: add the marketplace `l-baguette/delegate-skill` (Git ref `main`, no sparse paths) under Plugins, then install Delegate Brief. Or upload `delegate.zip` from Releases under Plugins → Skills → Add → Upload from your computer.

**claude.ai / Claude desktop (skill only)**: download `delegate.skill` from Releases and add it under Skills.

**Any agent that reads SKILL.md**: copy `plugins/delegate-brief/skills/delegate/` into that agent's skills folder.

## Privacy

This plugin is instructions only. It collects, stores and sends no data, makes no network calls of its own, and contains no servers or scripts. Any files, repositories or apps a delegated task touches are accessed by your assistant's own tools, under your existing permissions and your provider's privacy terms (Anthropic for Claude, OpenAI for ChatGPT).

## Credits

Ideas adapted from earlier work on delegation, credited with thanks:
- [Jamie-BitFlight/claude_skills `delegate`](https://tessl.io/registry/skills/github/Jamie-BitFlight/claude_skills/delegate): orchestrator context as a budget, the anti-recursion worker marker, hypothesis labelling, reports as claims, re-dispatch only on new information
- [obra/superpowers](https://github.com/obra/superpowers): status codes, explicit model tiers, resuming the same implementer for fixes
- [paulrberg/agent-skills `claude-handoff`](https://claudeskills.info/skills/paulrberg/agent-skills/claude-handoff/): disjoint write scopes for parallel work, authority boundary, no polling dashboards
- [amelnagdy/delegate-skills](https://github.com/amelnagdy/delegate-skills): separation of duties, the orchestrator lands the change
- [jbaruch/sub-agent-delegation](https://tessl.io/registry/jbaruch/sub-agent-delegation): workers don't inherit skills, so name them explicitly

## License

MIT
