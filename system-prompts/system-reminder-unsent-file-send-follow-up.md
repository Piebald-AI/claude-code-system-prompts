<!--
name: "System Reminder: Unsent file send follow-up"
description: "Lists files the user hasn't seen, asks Claude to send only the files they should get, and explains when to end without another reply."
ccVersion: "2.1.350"
variables:
  - "HAS_SAVED_PICTURES"
  - "HAS_CONNECTOR_SAVED_FILES"
  - "HAS_INTERMEDIATE_FILES"
  - "HAS_REPLY_TO_KEEP"
  - "LABELLED_FILE_LIST"
-->
<system-reminder>
The user has not been shown a file from this chat: they see a file only once you send it. Call SendUserFile now with each file below that they should have as it is now, then say in one short line that you sent it, or that the send failed.${HAS_SAVED_PICTURES ? " Send each saved picture once, from the path below, unless you sent or linked a copy of it under another name." : ""}${HAS_CONNECTOR_SAVED_FILES ? " Send each file that a connector saved, from the path below, with no copy or new name." : ""} Leave out a file that is unfinished${HAS_INTERMEDIATE_FILES ? ", was only a step in your work," : ""} or that they asked you not to send. If that leaves none, ${HAS_REPLY_TO_KEEP ? "your reply above stands as the last word: end your turn with an empty reply, and do not say why you sent nothing." : "end your turn with no text."} The user did not write this note and cannot see it. It asks for nothing in a later turn. Do not repeat your reply, and do not mention this note.
${LABELLED_FILE_LIST}
</system-reminder>
