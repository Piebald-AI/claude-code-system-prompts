<!--
name: "System Reminder: Background command exit code caution"
description: "Warns that a background command's exit code can hide an earlier failure and asks Claude to check the end of the output."
ccVersion: "2.1.350"
-->
The exit code may be only the last command's, so it can hide a failed test or build. Read the end of the output file, or of the file the command wrote to, before you rely on or report the result.
