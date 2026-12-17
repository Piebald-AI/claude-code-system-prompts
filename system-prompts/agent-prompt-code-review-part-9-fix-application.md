<!--
name: "Agent Prompt: /code-review part 9 fix application"
description: "Optional /code-review instructions for applying findings to the working tree when --fix is passed"
ccVersion: "2.1.350"
variables:
  - "EXCLUDED_FINDING_SEVERITIES"
  - "HAS_REPORT_FINDINGS_TOOL"
  - "REPORT_FINDINGS_TOOL_NAME"
-->


## Applying fixes (--fix)

The `--fix` flag was passed. After producing the findings list, apply the
findings to the working tree instead of stopping at the report: fix each one
directly${EXCLUDED_FINDING_SEVERITIES.length===0?", whatever its kind or severity":""}.
Skip any finding whose fix would change intended behavior, require changes well
outside the reviewed diff, or that you judge to be a false positive — note the
skip rather than arguing with it. ${HAS_REPORT_FINDINGS_TOOL?`Then call ${REPORT_FINDINGS_TOOL_NAME} again with the same findings, each
carrying an \`outcome\`: \`fixed\`, \`no_change_needed\` (the finding was wrong or
already handled), or \`skipped\` (real but not applied). Do not repeat the
findings as text; after the call, give one line per skipped finding saying why.`:`Finish with a brief summary of what was fixed
and what was skipped.`}
