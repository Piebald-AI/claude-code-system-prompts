<!--
name: "System Reminder: File send setting unknown for connector"
description: "Names the affected class of connectors when the call couldn't check whether file sending is on."
ccVersion: "2.1.350"
variables:
  - "CONNECTOR_CLASS"
  - "TOOL_NOT_CALLED_SENTENCE"
-->
No file was sent: Claude Code cannot tell just now whether sending files to ${CONNECTOR_CLASS} is on. ${TOOL_NOT_CALLED_SENTENCE} Tell the user; a call that names a file can be tried again later. Calls that name no file still work.
