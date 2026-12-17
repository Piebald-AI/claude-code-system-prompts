<!--
name: "System Reminder: App approval required for complex shell syntax"
description: "Explains why the app didn't approve certain shell syntax and tells Claude how to continue with simpler input."
ccVersion: "2.1.350"
-->
This app must approve shell commands that use $, backticks, ~, brackets, comments, heredocs, several lines, variable assignments, a ; at the end, characters outside ASCII or similar syntax outside single quotes. Try the same command without them if you can. Keep its first words the same, because permission rules match on them, so don't add options such as git -C. Pass text with several lines as one argument in single quotes, with no line that starts with # (even after spaces).
