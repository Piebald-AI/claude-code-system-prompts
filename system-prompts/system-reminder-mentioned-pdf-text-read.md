<!--
name: "System Reminder: Mentioned PDF text read"
description: "Tells Claude to use Read without a pages argument when a longer mentioned PDF is available as text only."
ccVersion: "2.1.350"
variables:
  - "MENTIONED_FILE_LABEL"
  - "MENTIONED_PATH_REFERENCE"
  - "MENTION_PATH_NOTE"
-->
The user @-mentioned ${MENTIONED_FILE_LABEL}. File contents are not attached automatically in this session: call Read on ${MENTIONED_PATH_REFERENCE}, with no `pages`, before responding. Read returns a PDF of up to 10 pages whole, and the text of all pages of a longer PDF, so no Skill or shell command is needed just to read it.${MENTION_PATH_NOTE}
