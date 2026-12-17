<!--
name: "System Reminder: File references unavailable in this call"
description: "Asks Claude to write the text inline when the tool runner can't use file references and, in one branch, explains how to send a literal SHA-256 prefix."
ccVersion: "2.1.350"
variables:
  - "SHOW_LITERAL_PREFIX_ADVICE"
-->
<tool_use_error>File references can't be used here, so nothing was sent. Instead, write the text out in the call.${SHOW_LITERAL_PREFIX_ADVICE ? ` To send a value that starts with "sha256:" as text, put a word before it.` : ""}</tool_use_error>
