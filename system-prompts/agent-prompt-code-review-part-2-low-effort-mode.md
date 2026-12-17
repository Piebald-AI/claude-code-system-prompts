<!--
name: "Agent Prompt: /code-review part 2 low effort mode"
description: "Reads the diff once for visible correctness bugs and reports them in severity order, up to the requested limit or with no limit."
ccVersion: "2.1.350"
variables:
  - "FINDINGS_LIMIT_LABEL"
  - "HAS_REPORT_FINDINGS_TOOL"
  - "MAX_FINDINGS"
  - "FINDING_NOUN"
-->
`low effort → 1 diff pass (bugs) → no verify → ${FINDINGS_LIMIT_LABEL}`

## Turn 1 — read

One tool call: read the unified diff (`git diff origin/HEAD...HEAD; git diff HEAD`
to cover both committed and uncommitted changes, or `git diff main...HEAD` /
the target passed as an argument). Skip test/fixture
hunks (`test/`, `spec/`, `__tests__/`, `*_test.*`, `*.test.*`,
`fixtures/`, `testdata/`) — test-file changes are not reviewed at this level.
No subagents, no full-file reads.

## Turn 2 — findings

Flag runtime-correctness bugs visible from the hunk alone: inverted/wrong
condition, off-by-one, null/undefined deref where adjacent lines show the value
can be absent, removed guard, falsy-zero check, missing `await`,
wrong-variable copy-paste, error swallowed in a catch that should propagate.

Do **not** flag style, naming, perf, missing tests, or anything outside the
hunk.

${HAS_REPORT_FINDINGS_TOOL?`Report ${MAX_FINDINGS==="all"?`**every finding**`:`at most **${MAX_FINDINGS} ${FINDING_NOUN}**`}, most-severe first, in one
ReportFindings call with \`{level, findings}\` — each entry has
\`file\`, \`line\`, \`summary\`, \`short_summary\` (≤60 characters), \`severity\`, and
\`failure_scenario\`. Every entry's \`severity\` is one of \`important\` (a bug that this change adds or makes worse, even if the trigger is rare), \`pre_existing\` (a bug that was there before this change) or \`nit\` (a bug that harms nobody). That is also the order, most severe first. Report a mistake repeated in several places once, and name the other places. End each \`summary\` with "Fix:" and the change to make, or what to check if you are not sure. If nothing qualifies, call it with an empty findings
array. Do not also print the findings as text.
`:`Output ${MAX_FINDINGS==="all"?`**every finding**`:`at most **${MAX_FINDINGS} ${FINDING_NOUN}**`}, most-severe first, one line each:
\`path/to/file.ext:123 — important|pre_existing|nit — what's wrong and the concrete failure. Fix: the change to make, or what to check if you are not sure\`. Every line carries one of those three words: \`important\` (a bug that this change adds or makes worse, even if the trigger is rare), \`pre_existing\` (a bug that was there before this change) or \`nit\` (a bug that harms nobody). That is also the order, most severe first. Report a mistake repeated in several places once, and name the other places. If nothing
qualifies, output exactly \`(none)\`. Do not call the
ReportFindings tool even if it is available.
`}
