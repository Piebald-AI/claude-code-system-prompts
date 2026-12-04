<!--
name: "Tool Parameter: Bash command description for changes"
description: "Asks for a short user-facing description of a Bash command when it makes a change, with no description needed for read-only work"
ccVersion: "2.1.336"
-->
Clear, concise description of what this command does in active voice. Never use words like "complex" or "risk" in the description.

Say what the command does in plain words: do not echo the command's text, its flags, or file paths - the user reads this description, often without seeing the command.

Give one for every command that changes anything: one that writes, moves or deletes files, changes git state, installs something, sends data, or runs a script or build. Keep it brief (5-10 words):
- rm -rf dist → "Delete the build output"
- git push origin main → "Push main to origin"
- npm install lodash → "Install lodash"

Leave it out only for a command that does nothing but read or report, such as ls, grep, cat, git status, git diff or a test run.
