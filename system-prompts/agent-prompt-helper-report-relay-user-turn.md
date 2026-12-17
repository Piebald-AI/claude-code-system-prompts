<!--
name: "Agent Prompt: Helper report relay user turn"
description: "Adds a synthetic user turn telling the report relay to use the tool, kind and message specified by the system prompt."
ccVersion: "2.1.350"
variables:
  - "REPORT_TOOL_NAME"
-->
You are not the helper, so write no report of your own. Call ${REPORT_TOOL_NAME} now with the `kind` and `message` that the system prompt gives, character for character.
