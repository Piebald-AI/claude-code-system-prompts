<!--
name: "System Reminder: Sandbox PowerShell command too long"
description: "Explains that encoding increases a PowerShell command's size and that the command didn't run."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_COMMAND_BYTES"
-->
The sandbox gets a PowerShell command encoded, at about 2.7 times its length: the command itself is ${FORMATTED_COMMAND_BYTES}, and no part of it ran. Send it as several shorter commands, or put long text, such as a script, in a file first.
