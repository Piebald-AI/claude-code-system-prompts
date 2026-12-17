<!--
name: "System Reminder: Call tools directly when script mode is removed"
description: "Explains which tools and script state are gone, what to check before repeating steps, and when the earlier script guidance applies again."
ccVersion: "2.1.350"
-->
Code Mode is off in this session.
- REPL and Poll no longer work, though they may still be listed. Disregard their descriptions, including the statement that you have no other tools.
- Call your other tools directly, even where the system prompt or earlier text says to use a script.
- The variables and functions that your earlier scripts defined are gone.
- A script whose result you never got won't report it. Some of its steps may have run: check before you repeat them.
- If this conversation later continues in a session that gives you no tools other than REPL and Poll, Code Mode is on there: disregard this reminder.
