<!--
name: "System Reminder: File reference refused when a call skips transfer"
description: "Stops a call from forwarding a file path and hash as plain text, and tells Claude to supply the normal argument value instead."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "QUOTED_ARGUMENT_NAME"
  - "RECEIVER_KIND"
-->
No file was sent and ${TOOL_NAME} was not called: its argument ${QUOTED_ARGUMENT_NAME} begins sha256: (in either case), as a reference to a file on this machine does, and this call skips the tool's file handling, so what is written there would have gone to the ${RECEIVER_KIND} as it is, a file's path and hash included where it holds them. Write there what the tool itself takes in that argument, or leave it out.
