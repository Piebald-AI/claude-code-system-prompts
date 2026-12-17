<!--
name: "System Reminder: WebFetch partial page read"
description: "Reports the character range that a fetch read and supplies the offset for the next read."
ccVersion: "2.1.350"
variables:
  - "WEB_FETCH_TOOL_NAME"
  - "TOTAL_CHARACTERS"
  - "START_OFFSET"
  - "END_OFFSET"
  - "UNREAD_CHARACTERS"
-->


[${WEB_FETCH_TOOL_NAME} note: this page's text is ${TOTAL_CHARACTERS} characters long and the answer above covers only characters ${START_OFFSET} to ${END_OFFSET}; the final ${UNREAD_CHARACTERS} were not read — to read on, call ${WEB_FETCH_TOOL_NAME} again with the same url and offset: ${END_OFFSET}.]
