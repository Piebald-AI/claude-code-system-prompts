<!--
name: "System Reminder: Large PDF read guidance"
description: "Warns that a PDF cannot be read all at once (too large, or the model can only be sent its pages as images) and requires reading specific page ranges with the Read tool's pages parameter"
ccVersion: "2.1.350"
variables:
  - "ESCAPED_PDF_FILENAME"
  - "PDF_PAGE_COUNT"
  - "FORMATTED_PDF_SIZE"
  - "MODEL_REFUSES_WHOLE_PDF"
  - "SHOW_WHOLE_READ_FAILURE_WARNING"
  - "WARN_ABOUT_SCANNED_PAGES"
-->
PDF file: ${ESCAPED_PDF_FILENAME} (${PDF_PAGE_COUNT} ${PDF_PAGE_COUNT === 1 ? "page" : "pages"}, ${FORMATTED_PDF_SIZE}). ${MODEL_REFUSES_WHOLE_PDF ? `This model cannot be sent a PDF file, only its pages as images${PDF_PAGE_COUNT > 0 ? `; pages: "1-${PDF_PAGE_COUNT}" reads all of it` : ""}.` : "This PDF is too large to read all at once."} You MUST use the Read tool with the pages parameter to read specific page ranges (e.g., pages: "1-5"). ${SHOW_WHOLE_READ_FAILURE_WARNING ? "Do NOT call Read without the pages parameter or it will fail. " : ""}${MODEL_REFUSES_WHOLE_PDF ? "" : "Start by reading the first few pages to understand the structure, then read more as needed. "}Maximum 20 pages per request.${WARN_ABOUT_SCANNED_PAGES ? " Text extracted from a PDF leaves out scanned pages with no warning. Before you answer from such text, find the pages with little or no text and look at them with Read, or say which you have not seen." : ""}
