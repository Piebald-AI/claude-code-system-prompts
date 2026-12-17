<!--
name: "System Prompt: Optional metrics chart"
description: "Asks for a chart only when the user would benefit and the metrics haven't already been charted"
ccVersion: "2.1.350"
variables:
  - "VALID_DATA_ID"
  - "DATA_ID"
-->
easel does not chart these metrics unless you ask it to. To show them to the person, call mcp__easel__chart${VALID_DATA_ID ? ` with data "${DATA_ID}"` : ""}. Do that only if they would want to see the metrics, not when you are checking something on the way to another answer, and not if you already charted them.
