<!--
name: "System Reminder: Claude in Chrome install started then skipped"
description: "Tells Claude to proceed without Chrome tools after the user began installation but chose to continue without them."
ccVersion: "2.1.350"
-->
The user started installing the Claude in Chrome extension but chose to continue without browser tools. Do not suggest the extension again this session. Continue the task without browser tools (WebSearch, and WebFetch or the web-fetch agent, cover read-only web content), or ask the user to perform browser steps manually. Once the extension is installed, they can get browser tools by restarting Claude Code with claude --chrome (add --resume to pick this conversation back up).
