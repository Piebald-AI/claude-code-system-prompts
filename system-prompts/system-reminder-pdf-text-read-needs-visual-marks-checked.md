<!--
name: "System Reminder: PDF text read needs visual marks checked"
description: "Adds a PDF extraction warning that tells Claude to open relevant marked pages before relying on their extracted text."
ccVersion: "2.1.350"
variables:
  - "PDF_PATH"
  - "FORMATTED_PDF_SIZE"
  - "PAGE_SCOPE"
  - "PICTURE_PAGE_NOTICE"
  - "PDF_READER_TOOL"
-->
PDF file read: ${PDF_PATH} (${FORMATTED_PDF_SIZE}). This is the text of ${PAGE_SCOPE}. It shows no pictures, charts or scanned pages: those are in the file alone. ${PICTURE_PAGE_NOTICE} This text leaves out strike-outs, notes and stamps. For every question in this chat, later ones too: if your answer rests on a page listed as holding pictures, drawings or marks and you have not opened that page, open it with ${PDF_READER_TOOL} first, even if other pages held only a logo.
