<!--
name: "System Reminder: PDF file content isn't shown"
description: "Tells the model to read the file when the PDF result doesn't include the PDF's contents."
ccVersion: "2.1.350"
variables:
  - "PDF_FILE_READ_MESSAGE"
-->
${PDF_FILE_READ_MESSAGE.replace("PDF file read:", "PDF file:")}. The content of this file is not shown here. Read the file to see it.
