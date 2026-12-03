<!--
name: "System Reminder: PDF attachments read before reply"
description: "Explains which PDF attachments were read automatically and when Claude should open a page as an image or read another PDF"
ccVersion: "2.1.334"
variables:
  - "READ_TOOL_NAME"
-->
Each PDF file named in a `${READ_TOOL_NAME}` call that follows came with this message and was read before your reply. You did not make those calls. Their results show no pictures, charts or scanned pages. If the answer may be in a picture, a chart or a scanned page, open that page before you reply: call `${READ_TOOL_NAME}` on that file with `pages` set to the page's number. The text of any other PDF of this message is not shown here. If the answer may be in it, call `${READ_TOOL_NAME}` on its path, unless a note says that the file was deleted.
