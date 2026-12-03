<!--
name: "Data: SendUserFile linked copy tool unavailable"
description: "Explains which files weren't sent when no tool can copy them from a linked computer and how to send a cloud file instead"
ccVersion: "2.1.335"
variables:
  - "SEND_USER_FILE_FAILURE_PREFIX"
  - "MISSING_FILE_REFS"
  - "AVAILABLE_UPLOADS"
  - "SEND_USER_FILE_TOOL_NAME"
-->
${SEND_USER_FILE_FAILURE_PREFIX} no tool here can copy ${MISSING_FILE_REFS.join(", ")} into the chat, so nothing was sent.${AVAILABLE_UPLOADS.length>0?" The other files can be sent on their own.":""} If the file is in this chat's own cloud environment, send it by its absolute path: ${SEND_USER_FILE_TOOL_NAME} takes a ref only for a file on a linked computer. Otherwise that computer may be offline, Claude Code or the Claude app there may be too old, or it may be linked in a way that can't send files yet: tell the person this, name the files that weren't sent, and if such a tool appears later, copy and send again.
