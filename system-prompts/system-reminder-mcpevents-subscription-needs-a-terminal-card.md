<!--
name: "System Reminder: McpEvents subscription needs a terminal card"
description: "Explains which characters can’t be shown faithfully on an app approval card and when to reword a subscription description."
ccVersion: "2.1.350"
-->
The server, the event, the arguments or the description holds text that a card may not show as it is, such as line breaks, curly quotes, runs of spaces, marks of no width, what looks like a token or a description of over 100 characters. Only Claude Code's own prompt shows those, in a terminal that the person started. If they are in the description, reword it.
