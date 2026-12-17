<!--
name: "System Reminder: More than one project document at a path"
description: "Tells Claude to explain the ambiguity and direct the user to remove the unwanted document in claude.ai."
ccVersion: "2.1.350"
variables:
  - "DOCUMENT_PATH"
-->
Nothing in the project was changed because it has more than one doc at "${DOCUMENT_PATH}", and this tool can't tell them apart. Tell the user that in claude.ai they can remove the one they don't want.
