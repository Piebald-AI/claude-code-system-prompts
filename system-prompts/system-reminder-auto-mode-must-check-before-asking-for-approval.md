<!--
name: "System Reminder: Auto mode must check before asking for approval"
description: "Explains why the call didn't produce an approval prompt and allows one more attempt."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
${TOOL_NAME} was not run: it needs the user's approval, which this session asks for only after the safety check has passed the call. You may make the call once more. If it is refused again, tell the user what you could not do.
