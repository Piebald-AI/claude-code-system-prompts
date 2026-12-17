<!--
name: "System Reminder: App tool unavailable after listing failure"
description: "Tells Claude to retry a missing app tool once after its server fails to list tools, and to describe a second failure without naming the server."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_TOOL_NAME"
-->
<tool_use_error>Error: No such tool available: ${REQUESTED_TOOL_NAME}. The app's own tool server couldn't list its tools, so this tool isn't available yet. Try once more later in this turn. If that fails too, say in plain words that something went wrong on our end, and don't name this server or describe its failure.</tool_use_error>
