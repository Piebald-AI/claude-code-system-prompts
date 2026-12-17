<!--
name: "System Reminder: MCP file object or path refusal"
description: "Rejects an MCP call that supplied a file object and explains what the identified argument can accept."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "ARGUMENT_NAME"
  - "RECEIVER_KIND"
  - "ARGUMENT_ACCEPTS_LOCAL_PATH"
-->
No file was sent and ${TOOL_NAME} was not called: the argument ${ARGUMENT_NAME} holds an object with an id, a mimeType and a size, which is how a file is written for ${RECEIVER_KIND}. ${ARGUMENT_ACCEPTS_LOCAL_PATH?`Claude Code does not pass such an object on; a call with none in ${ARGUMENT_NAME} is still sent. To send a file on this computer there, write it as an object with the one member "local_file_path", its path.`:`Claude Code sends no file through ${ARGUMENT_NAME} and does not pass such an object on. Do not retry with one there. Tell the user if they asked for a file to go this way. A call with no such object in ${ARGUMENT_NAME} is still sent.`}
