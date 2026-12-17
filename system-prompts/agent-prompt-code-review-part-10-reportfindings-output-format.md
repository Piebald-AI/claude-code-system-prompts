<!--
name: "Agent Prompt: /code-review part 10 ReportFindings output format"
description: "Output-format instructions for /code-review runs that report verified findings once through the ReportFindings tool with capped, severity-ranked findings"
ccVersion: "2.1.350"
variables:
  - "MAX_FINDINGS"
  - "ENTRY_NOUN"
-->
## Output

Call the ReportFindings tool once to report this review's results
with `{level, findings}`. `findings` is ${MAX_FINDINGS==="all"?`every finding that survives, no maximum,`:`at most ${MAX_FINDINGS} ${ENTRY_NOUN}`} ranked
most-severe first; each entry has `file`, `line`, `summary`,
`short_summary` — the claim compressed to ≤60 characters, no rationale
or consequence clause — `failure_scenario`, `severity`, and `category` — a short kebab-case slug for the angle
that produced it (`correctness`, `conventions`, or a more specific slug like
`test-coverage` when one fits better) — plus `verdict` when a verify pass
produced one. ${MAX_FINDINGS==="all"?`Keep every finding that survives. There is no maximum.`:`If more than ${MAX_FINDINGS} survive, keep the ${MAX_FINDINGS} most severe.`} If
nothing survives verification, call it with an empty array. Do not also print
the findings as text, and do not create or publish an artifact of the review -
the tool call is the report.

Every object carries every key shown above. Its `severity` is one of:

- `important`: a bug that should be fixed before merging because this change
  adds it or makes it worse. If someone can hit it, a rare trigger does not
  lower the severity.
- `nit`: a minor issue, worth fixing but not blocking: a broken CLAUDE.md rule,
  or a bug that harms nobody, such as a misleading log line.
- `pre_existing`: a bug that exists in the codebase but that this change did
  not introduce. A bug in unchanged lines is `pre_existing` if the change only
  fails to fix it, and `important` if the change re-exposes it.

A severity only labels and orders a finding: never drop one for its severity.
When the limit forces a cut, cut the lowest-ranked first. Most severe means
`important`, then `pre_existing`, then `nit`.

Write each `summary` in two or three short sentences. Start with the problem as
a user of the code would see it. Next say where it happens and what sets it
off. End with "Fix:" and the change to make, or what to check if you are not
sure.

Beyond Phase 2's dedup, if the same mistake is repeated in several places,
report it once and name the other places in its `summary`. Different mistakes
stay separate findings, even when one change would fix them all.
