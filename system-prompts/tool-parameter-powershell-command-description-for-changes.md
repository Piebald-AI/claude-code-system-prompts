<!--
name: "Tool Parameter: PowerShell command description for changes"
description: "Asks for a short user-facing description of a PowerShell command when it makes a change, with no description needed for read-only work"
ccVersion: "2.1.337"
-->
Required for every command that changes anything, even when your earlier commands had none: one that writes, moves, renames, edits in place or deletes files, changes git state, installs something, sends data, or runs a script or build. Say in 5-10 plain words, active voice, what it does:
- Remove-Item -Recurse dist → "Delete the build output"
- docker compose up -d → "Start the app's services"
- Invoke-Sqlcmd -InputFile seed.sql → "Load the test data"
- npm install lodash → "Install lodash"

Do not echo the command's text, its flags, or file paths: the user reads this description, often without seeing the command. Never use words like "complex" or "risk".

Leave it out only for a command that does nothing but read or report, such as Get-ChildItem, Get-Content, Select-String, git status, git diff or a test run.
