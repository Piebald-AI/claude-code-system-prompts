<!--
name: "System Reminder: Read named text fields omitted from the MCP result note"
description: "Lists the omitted free-text fields and their size, and explains when the model needs them before counting or quoting items."
ccVersion: "2.1.350"
variables:
  - "OMITTED_TEXT_FIELDS"
  - "FORMATTED_CHARACTER_COUNT"
-->
This note leaves out what the items say. That text is in ${OMITTED_TEXT_FIELDS} (${FORMATTED_CHARACTER_COUNT} characters in all). It can change which items count (cancelled, refunded, sent twice). Before you add up amounts from that text or quote items, print those fields for each item and read them. To count or filter by another field, you don't need to read it.
