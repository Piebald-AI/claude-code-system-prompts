<!--
name: "System Reminder: File Edit result shows nearby context"
description: "Appends the beginning of the file and nearby lines when the edited part was not already in model context."
ccVersion: "2.1.350"
variables:
  - "FILE_START_AND_EDIT_EXCERPT"
-->
You may not have seen this part of the file. Its first lines and the lines around your edit:
${FILE_START_AND_EDIT_EXCERPT}
