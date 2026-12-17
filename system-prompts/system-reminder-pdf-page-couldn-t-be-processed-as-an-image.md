<!--
name: "System Reminder: PDF page couldn't be processed as an image"
description: "Identifies the PDF page that failed to render and tells the model to read the remaining pages."
ccVersion: "2.1.350"
variables:
  - "PAGE_NUMBER"
  - "PROCESSING_CAUSE_SUFFIX"
-->
Page ${PAGE_NUMBER} could not be processed as an image${PROCESSING_CAUSE_SUFFIX}. Read the other pages without it.
