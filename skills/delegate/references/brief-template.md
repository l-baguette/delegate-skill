# Brief template

Omit sections that would be empty instead of guessing at them. XML-style tags or bold headings both work; tags suit Claude, either suits GPT models.

## Core template

```
You are a delegated worker. Do not delegate further.
[condensed contract from SKILL.md step 3 (code) or worker-contract.md (general)]

<goal>
[One or two sentences: what "done" looks like as an observable result.]
</goal>

<context>
[Why this is being done and how it fits the larger project. One short paragraph.]
</context>

<orient_first>
Read [agent rule file], [README], [graphify-out/GRAPH_REPORT.md], and the vault notes [paths] before
starting. Use them as a map: follow links into what this task touches; don't read everything.
</orient_first>

<locations>
- [Repo / folder / doc / sheet / link]: [path or URL] ([branch, tab, or other locator])
- Likely involved: [paths]
- Off limits: [paths or areas]
</locations>

<task>
[Numbered steps or a precise spec, scoped to named files, sections or items.]
</task>

<decisions_and_constraints>
- [User decision, with the reason if it matters]
- [Constraint: contract that must not break, format, length, voice]
- Open point: [gap the user's decisions don't settle] Default: [your safer reading]
- Hypothesis to verify: [belief you didn't check]
- Added by dispatcher: [assumption you added, and why]
</decisions_and_constraints>

<skills>
[Only if needed: skill name, path, and when to use it.]
</skills>

<out_of_scope>
Make only the changes requested. Don't touch [areas]. No extra refactors, features or rewrites.
</out_of_scope>

<stop_and_ask>
Stop and report before [task-specific risky actions]. Also stop if the task is materially different
from this brief.
</stop_and_ask>

<verify>
[Exact checks and what counts as passing. Include their output in the report.]
</verify>

<budget>
[Open-ended work only] If not done after roughly [N] steps, stop and report progress so far.
</budget>

<report>
STATUS line first, then Changed / Verified / Decisions / Open in under ~200 words.
Longer material goes to [path]; return the path.
</report>
```

Starting queries make orientation cheap. Prefer `<orient_first>` lines like
`graphify query "where is aggregation computed" --budget 2000` or `rg -l "credibility" ~/Vault/CredScore`
over "read the report and the vault".

## Small-task version

For a fix touching one or two files with no open questions:

```
You are a delegated worker. Do not delegate further.
[condensed contract]

Goal: [one sentence]
Where: [file paths]; project rules in [CLAUDE.md/AGENTS.md if any]
Do: [the change, precisely]
Keep: [the one or two constraints that matter]
Check: [one command or check]
Report: STATUS line, then what changed and the check's output.
```

## Variants by task type

Swap these into the core template's goal, verify and report sections.

**Code**
- Goal: the behaviour change, observable (a test passes, the CLI prints X, the page renders Y).
- Verify: the project's own test, lint, typecheck and build commands, scoped to the package; for a bug, the reproduction fails before and passes after; any output another system reads stays identical unless the change is to that output.
- Report: changed files, commands with their key output, and the base commit or branch.

**Data and analysis**
- Goal: the question answered or artifact produced (a table, chart, or file at a path).
- Verify: row counts and totals reconcile to the source, magnitudes are plausible, results reproduce from a clean run, and a seed is set if anything is random.
- Report: the headline numbers, where code and outputs live, assumptions, and data caveats.

**Writing and editing**
- Goal: the piece, its audience, its length, and where it goes.
- Verify: it meets the length and format, uses the required voice and avoids banned words, every fact traces to the sources given, and nothing locked was changed.
- Report: where the draft is, plus a short note of what was cut, compressed or reordered.

**Research**
- Goal: the question and the decision it feeds.
- Verify: every factual claim carries a source, sources are recent enough for the topic, and facts, inference and speculation are kept apart.
- Report: answer first, then key evidence with sources, then confidence and gaps. Put the full memo in a file.

**Documents, sheets and slides**
- Goal: the file, what changes in it, and the format skill to use.
- Verify: the file opens, the formulas recalculate without errors, the layout isn't broken, and locked parts are unchanged.
- Report: the path or link, and what changed by section, slide or range.

**Connected apps and browser**
- Goal: the outcome (drafts prepared, items found, records updated).
- Verify: re-read the changed items; nothing was sent, posted, purchased or shared.
- Report: what was prepared and where it is waiting for the user's review.

---

## Filled example: code with conversation decisions

The conversation settled exponential recency weighting (half-life in days, default 365), a plain minimum of 3 statements, and keeping the output column. Then: "add the decay-weighted aggregation, CLI flags, tests, and update the Methodology note. /delegate"

```
You are a delegated worker. Do not delegate further.
<contract>[condensed contract]</contract>

<goal>credscore gains an optional decay-weighted aggregation method behind CLI flags, with tests
passing and the vault's Methodology note describing it. Default output unchanged.</goal>

<context>credscore turns per-statement fulfilment scores into per-company credibility scores that a
portfolio notebook outside the repo reads. Aggregation is currently a plain per-ticker mean.</context>

<orient_first>Run `graphify explain "simple_mean"` and `graphify callers load_scored` in the repo (fall back to
graphify-out/GRAPH_REPORT.md if the CLI is missing). Then read the vault notes CredScore/Methodology.md,
"Open Questions.md" and Portfolio.md only. Ignore other vault notes.</orient_first>

<locations>
- Repo: ~/Projects/credscore (git, branch main, clean tree)
- Likely involved: src/credscore/aggregate.py, src/credscore/cli.py, tests/test_aggregate.py
- Note to update: ~/Vault/CredScore/Methodology.md
- Off limits: extract.py, data/, other vault notes
</locations>

<task>1. Decay function beside simple_mean: w = 0.5 ** (age_days / half_life_days) ...
2. CLI: --method {mean,decay} (default mean), --half-life-days (365), --min-statements (3) ...
3. Tests ... 4. Methodology note ...</task>

<decisions_and_constraints>
- Exponential, not linear. Half-life in days, default 365.
- Minimum is a plain count of 3; companies below it are left out. Not sum-of-weights.
- Output column stays `credibility`; the notebook depends on it.
- Open point: the min rule could also affect the default mean path. Default: apply it only under decay.
- Added by dispatcher: age is measured from the latest call_date in the input unless --as-of is given.
- Hypothesis to verify: call_date is an ISO date string in the CSV.
</decisions_and_constraints>

<stop_and_ask>Before adding a dependency or changing the output schema.</stop_and_ask>
<verify>pytest -q passes; default CLI output byte-identical before/after; decay output keeps both columns.</verify>
<report>STATUS line, then Changed / Verified / Decisions / Open, under 200 words.</report>
```

## Filled example: writing, paste-ready for a new chat

```
**New chat brief: tighten a cover letter**
Paste this into a new chat, choose a standard model, and attach cover_letter_v3.docx and
voice_profile.md.

You are a delegated worker. Do not delegate further.
<contract>[condensed contract]</contract>

<goal>A tightened cover letter, at most 350 words, as a .docx with the same formatting.</goal>
<context>Internship application to an asset manager. The draft is too long and generic in
the second paragraph.</context>
<orient_first>Read the attached voice_profile.md before editing.</orient_first>
<task>Cut to 350 words or fewer. Make paragraph 2 specific to the firm's fixed-income work, using
only facts in the draft. Keep the opening and closing sentences as written.</task>
<decisions_and_constraints>
- Preserve the writer's wording and rhythm; restructure and tighten, don't rewrite.
- Banned words (from the voice profile): "delve", "journey", "passionate".
</decisions_and_constraints>
<verify>Word count ≤ 350; no banned words; opening and closing sentences unchanged.</verify>
<report>STATUS line, the file, the final word count, and what was cut or reordered.</report>
```
