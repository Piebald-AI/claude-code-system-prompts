<!--
name: "System Reminder: Saved tool output was already truncated"
description: "Warns that searches and counts over the saved file omit part of the tool result."
ccVersion: "2.1.350"
variables:
  - "SAVED_CHARACTER_COUNT"
  - "SAVED_OUTPUT_PATH"
-->
[The output was cut before it was saved, so a search or a count covers only part of it. That ${SAVED_CHARACTER_COUNT}-character part was saved to ${SAVED_OUTPUT_PATH}.]
