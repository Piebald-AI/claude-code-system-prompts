<!--
name: "System Reminder: Message too long to attach files by reference"
description: "Tells Claude to shorten the message and either reference long content separately or send base64 in each attachment."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "SERVICE_NAME"
-->
This ${TOOL_NAME} call is over the 150,000 characters a call that attaches files by reference may come to, so files can't be attached to it by reference and nothing was sent to ${SERVICE_NAME}. Make the call again with a shorter message and any long text or typed attachment in a file attached by reference, or with each file's base64 in its attachment's "content".
