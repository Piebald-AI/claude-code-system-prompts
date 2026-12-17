<!--
name: "System Reminder: GetTask user call refusal for an MCP task"
description: "Explains that GetTask is called internally and tells the model how to end its reply while waiting for an MCP task."
ccVersion: "2.1.350"
-->
<tool_use_error>Error: No such tool available: GetTask. GetTask is not a tool you can call. Claude Code makes such a call itself, to hand you a result once its task has ended; calling it yourself only gets this answer. If an MCP task's result is all you are waiting for, tell the user where things stand and end your reply. Nothing ran for this call.</tool_use_error>
