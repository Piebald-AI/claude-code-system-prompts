<!--
name: "System Reminder: Skill shell preload skipped for piped arguments"
description: "Explains the skipped shell substitution in a skill and how to use its output without treating arguments as shell syntax."
ccVersion: "2.1.350"
variables:
  - "NUMBERED_PLACEHOLDER_NOTE"
  - "COMMAND_TEMPLATE"
-->
[shell command not run: it reads arguments that were piped in, so someone else may have written them. If you need this output, run the command with the shell tool, with the arguments quoted as plain text. Where a placeholder stands outside quotes, keep each argument a separate shell word.${NUMBERED_PLACEHOLDER_NOTE} The command, before its arguments were filled in: ${COMMAND_TEMPLATE}]
