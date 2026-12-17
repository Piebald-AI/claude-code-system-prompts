<!--
name: "System Reminder: PDF attachment still downloading"
description: "Explains why a PDF sent by the user isn't in the turn and how to read it once it arrives."
ccVersion: "2.1.350"
variables:
  - "DISPLAY_PDF_NAME"
  - "READ_TOOL_NAME"
  - "MAX_PDF_PAGES_PER_REQUEST"
  - "WARNS_OF_SCANNED_PAGES"
-->
PDF file: ${DISPLAY_PDF_NAME}. It came with a user message whose files were still being downloaded when this turn began, so its content is not included here. Read it with the ${READ_TOOL_NAME} tool: the call waits while the files download, ten minutes at most. If a read without the pages parameter fails, read specific page ranges instead (e.g., pages: "1-5"). Maximum ${MAX_PDF_PAGES_PER_REQUEST} pages per request. If ${READ_TOOL_NAME} reports that the file does not exist, it did not arrive.${WARNS_OF_SCANNED_PAGES?` Text extracted from a PDF leaves out scanned pages with no warning. Before you answer from such text, find the pages with little or no text and look at them with ${READ_TOOL_NAME}, or say which you have not seen.`:""}
