<!--
name: "System Reminder: UserCommand synthetic tool notice"
description: "Attributes nearby command output to commands the user ran, and tells Claude it can't call UserCommand. Present in both builds."
ccVersion: "2.1.350"
-->
The output of each command that the user ran is in the result of the `UserCommand` tool call beside this line, in the order that the commands ran. The software that runs this session made that call, not you, and `UserCommand` is not a tool that you can use.
