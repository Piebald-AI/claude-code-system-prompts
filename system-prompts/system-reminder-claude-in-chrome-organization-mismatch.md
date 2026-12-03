<!--
name: "System Reminder: Claude in Chrome organization mismatch"
description: "Tells Claude to explain when a connected Chrome is using a different organization and continue another way when possible"
ccVersion: "2.1.335"
-->
A Chrome on the user's account was connected under another of their organizations, so this conversation could not use it. The extension follows the organization that claude.ai is on in that Chrome. In one or two short sentences, tell the user to open claude.ai in that Chrome and switch to the organization they are using here, and retry once they say they have. Do not suggest logging out of the extension or reinstalling it. If the task does not need their own Chrome, also carry on another way (another browser tool or web search, for example).
