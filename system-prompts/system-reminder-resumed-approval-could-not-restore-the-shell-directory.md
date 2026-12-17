<!--
name: "System Reminder: Resumed approval could not restore the shell directory"
description: "Reports the failed directory change and explains how to retry the file call."
ccVersion: "2.1.350"
variables:
  - "DIRECTORY_CHANGE_FAILURE_REASON"
  - "DIRECTORY_REPORT_VERB"
  - "REPORTED_SHELL_DIRECTORY"
-->
This call was not run. Claude Code tried a cd to move the shell back to the directory where it was approved. It ended with this: ${DIRECTORY_CHANGE_FAILURE_REASON}
The shell's directory ${DIRECTORY_REPORT_VERB} ${REPORTED_SHELL_DIRECTORY}. If the call still makes sense, make it again with the file's absolute path; it may need approval again.
