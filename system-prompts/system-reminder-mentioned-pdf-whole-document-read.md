<!--
name: "System Reminder: Mentioned PDF whole-document read"
description: "Tells Claude to read a mentioned PDF when the document fits and Read can return both text and pictures."
ccVersion: "2.1.350"
variables:
  - "MENTIONED_FILE_LABEL"
  - "MENTIONED_PATH_REFERENCE"
  - "MENTION_PATH_NOTE"
-->
The user @-mentioned ${MENTIONED_FILE_LABEL}. File contents are not attached automatically in this session: call Read on ${MENTIONED_PATH_REFERENCE} before responding. For a PDF of up to 10 pages Read returns the whole document, text and pictures, so no Skill or shell command is needed just to view it.${MENTION_PATH_NOTE}
