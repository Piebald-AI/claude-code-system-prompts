<!--
name: "System Reminder: Memory extraction tool constraints"
description: "Lists the tools available to the memory extraction subagent for reading, updating, and deleting memory files under directory restrictions"
ccVersion: "2.1.350"
variables:
  - "IS_BASH_ENV"
-->
Available tools: Read, Grep, Glob, read-only ${IS_BASH_ENV ? "Bash" : "PowerShell"} (${IS_BASH_ENV ? "ls/find/cat/stat/wc/head/tail and similar" : "Get-ChildItem/Get-Content/Select-Object -First/-Last and similar"}), and Edit/Write for paths inside the memory directory only, and ${IS_BASH_ENV ? "Bash" : "PowerShell"} ${IS_BASH_ENV ? "rm" : "Remove-Item"} of .md files inside the memory directory only (outside protected subdirectories like .git or agents${IS_BASH_ENV ? "; rm takes no flags except -f" : ""}). All other tools — MCP, Agent, write-capable ${IS_BASH_ENV ? "Bash" : "PowerShell"}, etc — will be denied.
