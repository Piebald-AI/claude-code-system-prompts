<!--
name: "System Reminder: Auto mode cannot ask for a background action"
description: "Explains why a background tool call did not run when the safety check does not run for this session, without calling the action unsafe."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_TOOL_NAME"
-->
${REQUESTED_TOOL_NAME} was not run: auto mode's safety check does not run for this session, and auto mode does not put such a call to the user when it comes from outside the main conversation (a background agent, for example). This is not a judgment that it is unsafe. Calls of the main conversation that need the check are put to the user for approval. Continue with work that doesn't need this one, then tell the user that it was not run and why.
