<!--
name: "System Reminder: MCP server details too long for file-send approval"
description: "Tells the assistant why a file can't be sent when the approval prompt can't show the server's name and connection details in full."
ccVersion: "2.1.350"
variables:
  - "RECEIVER_IS_ADDRESS"
  - "TOOL_NOT_RUN_NOTE"
-->
No file was sent: this MCP server's name and ${RECEIVER_IS_ADDRESS?"address are":"command line are"} too long for Claude Code to show whole in its approval prompt, and it asks the user to approve sending files only to a server it can name in full. Tell the user that a shorter name or ${RECEIVER_IS_ADDRESS?"address":"command line, or fewer environment variables,"} would fit, and do not retry with a file. ${TOOL_NOT_RUN_NOTE} A call that sets no file argument is still sent.
