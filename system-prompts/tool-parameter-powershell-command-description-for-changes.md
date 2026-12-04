<!--
name: "Tool Parameter: PowerShell command description for changes"
description: "Asks for a short user-facing description of a PowerShell command when it makes a change, with no description needed for read-only work"
ccVersion: "2.1.336"
-->
Clear, concise description of what this command does in active voice.

Give one for every command that changes anything: one that writes, moves or deletes files, changes git state, installs something, sends data, or runs a script or build. Keep it brief (5-10 words):
- Remove-Item -Recurse dist → "Delete the build output"
- git push origin main → "Push main to origin"
- npm install lodash → "Install lodash"

Leave it out only for a command that does nothing but read or report, such as Get-ChildItem, Get-Content, Select-String, git status, git diff or a test run.
