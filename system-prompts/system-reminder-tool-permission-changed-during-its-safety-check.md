<!--
name: "System Reminder: Tool permission changed during its safety check"
description: "Tells Claude it can call the named tool again if needed after the session's permission settings changed mid-check."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
${TOOL_NAME} did not run. This session's permissions changed during its safety check. Repeat the ${TOOL_NAME} call if it is still needed.
