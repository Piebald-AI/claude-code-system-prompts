<!--
name: "System Reminder: MCP file send first approval unavailable"
description: "Explains where the user can first approve sending a file to the server and which new sessions can use that approval."
ccVersion: "2.1.350"
variables:
  - "RECEIVER_IS_ADDRESS"
  - "TOOL_NOT_CALLED_NOTICE"
-->
No file was sent: Claude Code asks the user before the first file that it sends to each MCP server. Here it cannot ask. Tell the user: Claude Code can send it where it can ask: in a terminal, VS Code, or the desktop app, in a mode other than Don't Ask. After one Yes there, new sessions ${RECEIVER_IS_ADDRESS ? "on this computer" : "in the same folder"} follow the tool's own setting, if that session and the new ones are signed in with /login to the same account. ${TOOL_NOT_CALLED_NOTICE}
