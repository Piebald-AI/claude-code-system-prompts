<!--
name: "System Reminder: Script shell background deadline guidance"
description: "Explains the script shell's configured background deadline and how to start a longer-running job."
ccVersion: "2.1.350"
variables:
  - "BACKGROUND_DEADLINE_MS"
  - "SHELL_TOOL_NAME"
  - "DEFAULT_TIMEOUT_MS"
  - "HAS_LONGER_MAXIMUM"
  - "MAXIMUM_TIMEOUT_MS"
-->
Time limit: in this session a command that moved to the background at its timeout is stopped after ${BACKGROUND_DEADLINE_MS} ms there, unless the script's output names a longer limit. To leave a job running, start it with `await ${SHELL_TOOL_NAME}({command, run_in_background: true, timeout})`. The call returns at once, the script's output names the task and the file with its output, and `timeout` is how long the job may run (${DEFAULT_TIMEOUT_MS} ms if you give none${HAS_LONGER_MAXIMUM?`, at most ${MAXIMUM_TIMEOUT_MS} ms`:""}).
