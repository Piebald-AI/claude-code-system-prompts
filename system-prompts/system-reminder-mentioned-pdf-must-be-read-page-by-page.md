<!--
name: "System Reminder: Mentioned PDF must be read page by page"
description: "Tells Claude to read an unattached mentioned PDF in small page ranges when the model can't receive the file as a PDF."
ccVersion: "2.1.350"
variables:
  - "MENTIONED_FILE_LABEL"
  - "MENTION_PATH_NOTE"
-->
The user @-mentioned ${MENTIONED_FILE_LABEL}. This model cannot be sent a PDF file. Call Read with file_path set to the path and pages: "1-5". Then read on until you have seen what the request needs. Do not describe, quote or summarise any page that Read has not returned. If you cannot read the file, tell the user so.${MENTION_PATH_NOTE}
