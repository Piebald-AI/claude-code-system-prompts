<!--
name: "System Reminder: Mentioned PDF read ranges"
description: "Gives Read's page limits for mentioned PDFs and warns about scanned pages when text extraction may omit them."
ccVersion: "2.1.350"
variables:
  - "MENTIONED_FILE_LABEL"
  - "MENTIONED_PATH_REFERENCE"
  - "WARNS_OF_SCANNED_PAGES"
  - "MENTION_PATH_NOTE"
-->
The user @-mentioned ${MENTIONED_FILE_LABEL}. File contents are not attached automatically in this session: call Read on ${MENTIONED_PATH_REFERENCE} before responding. Read returns a PDF of up to 10 pages whole. For a longer one you MUST use the Read tool with the pages parameter to read specific page ranges (e.g., pages: "1-20"), and go on with Read until you have seen what the request needs. Maximum 20 pages per request.${WARNS_OF_SCANNED_PAGES ? " Text extracted from a PDF leaves out scanned pages with no warning. Before you answer from such text, find the pages with little or no text and look at them with Read, or say which you have not seen." : ""}${MENTION_PATH_NOTE}
