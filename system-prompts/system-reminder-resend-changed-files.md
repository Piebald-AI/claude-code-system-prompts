<!--
name: "System Reminder: Resend changed files"
description: "Asks Claude to resend finished files that changed, send any it linked but didn't send, and briefly report the result"
ccVersion: "2.1.350"
variables:
  - "HAS_SAVED_PICTURES"
  - "HAS_CONNECTOR_SAVED_FILES"
  - "INTERMEDIATE_OUTPUT_OMISSION_NOTE"
  - "NO_FILES_TO_SEND_INSTRUCTION"
  - "GROUPED_FILE_DELIVERY_LINES"
-->
<system-reminder>
You changed a file after you sent it: the user still has the version that you sent. Call SendUserFile now with each file below that they should have as it is now, then say in one short line that you sent it, or that the send failed.${HAS_SAVED_PICTURES ? " Send each saved picture once, from the path below, unless you sent or linked a copy of it under another name." : ""}${HAS_CONNECTOR_SAVED_FILES ? " Send each file that a connector saved, from the path below, with no copy or new name." : ""} Leave out a file that is unfinished${INTERMEDIATE_OUTPUT_OMISSION_NOTE} or that they asked you not to send. If that leaves none, ${NO_FILES_TO_SEND_INSTRUCTION} The user did not write this note and cannot see it. It asks for nothing in a later turn. Do not repeat your reply, and do not mention this note.
${GROUPED_FILE_DELIVERY_LINES}
</system-reminder>
