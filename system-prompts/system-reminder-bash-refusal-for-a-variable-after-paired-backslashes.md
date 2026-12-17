<!--
name: "System Reminder: Bash refusal for a variable after paired backslashes"
description: "Explains why Bash didn't run a command whose paired backslashes would make a variable expand, and how to pass the text as intended."
ccVersion: "2.1.350"
variables:
  - "DISPLAYED_ARGUMENT"
-->
Not run: ${DISPLAYED_ARGUMENT} follows a pair of backslashes, so bash would replace it with its value. If that is empty, a path stops at the folder before it. For bash's value in a path, use a forward slash, as in App/${name:?}. To pass it on as text, to PowerShell for example, put that text in single quotes. In a here-document, quote its word instead, as in <<'END'.
