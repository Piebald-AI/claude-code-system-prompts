<!--
name: "Data: Command hook args setting"
description: "Describes how command hooks with an argument list run an executable directly."
ccVersion: "2.1.350"
variables:
  - "CLAUDE_PLUGIN_ROOT"
-->
Argument list for exec form. When present, `command` is resolved as an executable and spawned directly with these arguments — no shell. Path placeholders like ${CLAUDE_PLUGIN_ROOT} are substituted per-element as plain strings, so paths with quotes, $, or backticks never reach a shell parser. When absent, `command` runs through a shell (bash on POSIX, PowerShell on Windows without Git Bash).
