# Brief template

Leave out sections that would be empty instead of guessing at them. Tag-style section labels or bold headings both work.

## Core template

```
You are a delegated worker. Do not delegate further.
[the contract from SKILL.md step 3 for code, or the non-code version in worker-contract.md]

<goal>
[One or two sentences: what "done" looks like as an observable result.]
</goal>

<context>
[Why this is being done and how it fits the larger project. One short paragraph.]
</context>

<orient_first>
[The maps to use and the specific questions or notes to start from, for example: ask the
graphify graph where X is computed; search the vault for "Y" and read only the matching notes.]
</orient_first>

<locations>
- [Project / folder / document / sheet / link]: [location] ([branch, tab, or other locator])
- Likely involved: [files or sections]
- Off limits: [files or areas]
</locations>

<task>
[Numbered steps or a precise spec, scoped to named files, sections or items.]
</task>

<decisions_and_constraints>
- [User decision, with the reason if it matters]
- [Constraint: something that must not break, a format, a length, a voice]
- Open point: [gap the user's decisions don't settle] Default: [your safer reading]
- Hypothesis to verify: [belief you didn't check]
- Added by dispatcher: [assumption you added, and why]
</decisions_and_constraints>

<skills>
[Only if needed: the skill's name, where it lives, and when to use it.]
</skills>

<out_of_scope>
Make only the changes requested. Don't touch [areas]. No extra restructuring, features or rewrites.
</out_of_scope>

<stop_points>
Stop and report before [task-specific risky actions]. Also stop if the task is materially different
from this brief.
</stop_points>

<verify>
[Exact checks and what counts as passing. Include their results in the report.]
</verify>

<budget>
[Open-ended work only] If not done after roughly [N] steps, stop and report progress so far.
</budget>

<report>
STATUS line first, then Changed / Verified / Decisions / Open in under about 200 words.
Longer material goes in a file; give its location.
</report>
```

Specific starting questions make orientation cheap. "Ask the graph where aggregation is computed" or "search the vault for 'credibility' and read only the matches" costs far less than "read the report and the vault".

## Small-task version

For a fix touching one or two files with no open questions:

```
You are a delegated worker. Do not delegate further.
[the contract]

Goal: [one sentence]
Where: [files]; the project's instruction files for coding assistants, if any
Do: [the change, precisely]
Keep: [the one or two constraints that matter]
Check: [one check]
Report: STATUS line, then what changed and the check's result.
```

## Variants by task type

Swap these into the core template's goal, verify and report sections.

**Code**
- Goal: the behaviour change, observable (a test passes, the tool prints X, the page shows Y).
- Verify: the project's own test, lint, type and build checks, limited to the affected package; for a bug, the reproduction fails before and passes after; any output another system reads stays identical unless the change is to that output.
- Report: changed files, the checks with their key results, and the starting branch or version.

**Data and analysis**
- Goal: the question answered or the output produced (a table, chart, or file at a location).
- Verify: row counts and totals reconcile to the source, magnitudes are plausible, results reproduce from a clean run, and random seeds are fixed.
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
- Goal: the file, what changes in it, and the document-format skill to use.
- Verify: the file opens, formulas recalculate without errors, the layout isn't broken, and locked parts are unchanged.
- Report: the location or link, and what changed by section, slide or range.

**Connected apps and browser**
- Goal: the outcome (drafts prepared, items found, records updated).
- Verify: re-read the changed items; nothing was sent, posted, purchased or shared.
- Report: what was prepared and where it is waiting for the user's review.

---

## Filled example: code with conversation decisions

The conversation settled exponential recency weighting (half-life in days, default 365), a plain minimum of 3 statements, and keeping the output column name. Then: "add the decay-weighted aggregation, options for both values, tests, and update the Methodology note. /delegate"

```
You are a delegated worker. Do not delegate further.
<contract>[the contract]</contract>

<goal>The credibility project gains an optional decay-weighted aggregation method, selectable when
running it, with tests passing and the vault's Methodology note describing it. Default output unchanged.</goal>

<context>The project turns per-statement fulfilment scores into per-company credibility scores that a
portfolio notebook outside the project reads. Aggregation is currently a plain per-company mean.</context>

<orient_first>Ask the graphify graph to explain the current mean function and to list what uses the
loader (fall back to the graph report if graphify's tools aren't available). Then read only the vault
notes Methodology, Open Questions and Portfolio in the CredScore folder.</orient_first>

<locations>
- Project: the credscore folder (versioned, main branch, no uncommitted changes)
- Likely involved: the aggregate module, the command-line module, the aggregate tests
- Note to update: Methodology in the CredScore vault folder
- Off limits: the extraction module, the data folder, other vault notes
</locations>

<task>1. Decay-weighted mean beside the current mean: weight = 0.5 ^ (age in days / half-life in days) ...
2. Options to choose the method (mean stays the default), set the half-life (365) and the minimum (3) ...
3. Tests ... 4. Methodology note ...</task>

<decisions_and_constraints>
- Exponential, not linear. Half-life in days, default 365.
- The minimum is a plain count of 3; companies below it are left out. Not a sum of weights.
- The output column keeps its name; the notebook depends on it.
- Open point: the minimum could also affect the default mean. Default: apply it only to the decay method.
- Added by dispatcher: age is measured from the latest call date in the input unless an as-of date is given.
- Hypothesis to verify: call dates are stored as plain year-month-day text.
</decisions_and_constraints>

<stop_points>Before adding a new library or changing the output format.</stop_points>
<verify>All tests pass; default output identical before and after; decay output keeps both columns.</verify>
<report>STATUS line, then Changed / Verified / Decisions / Open, under 200 words.</report>
```

## Filled example: writing, paste-ready for a new chat

```
New chat brief: tighten a cover letter
Paste this into a new chat, choose a standard model, and attach the cover letter draft and the
voice profile.

You are a delegated worker. Do not delegate further.
<contract>[the non-code contract]</contract>

<goal>A tightened cover letter, at most 350 words, in the same file format and formatting.</goal>
<context>Internship application to an asset manager. The draft is too long and generic in
the second paragraph.</context>
<orient_first>Read the attached voice profile before editing.</orient_first>
<task>Cut to 350 words or fewer. Make paragraph 2 specific to the firm's fixed-income work, using
only facts in the draft. Keep the opening and closing sentences as written.</task>
<decisions_and_constraints>
- Keep the writer's wording and rhythm; restructure and tighten, don't rewrite.
- Banned words (from the voice profile): "delve", "journey", "passionate".
</decisions_and_constraints>
<verify>Word count of 350 or fewer; no banned words; opening and closing sentences unchanged.</verify>
<report>STATUS line, the file, the final word count, and what was cut or reordered.</report>
```
