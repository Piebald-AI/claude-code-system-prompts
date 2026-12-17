<!--
name: "System Reminder: File edit refused for unsupported text encoding"
description: "Explains why a file-edit tool leaves unsupported text untouched and what the user can do about it."
ccVersion: "2.1.350"
variables:
  - "FILE_ENCODING_STATUS"
  - "DAMAGED_UTF8_COMMAND_HINT"
-->
File ${FILE_ENCODING_STATUS}. These tools write UTF-8 (or UTF-16LE behind its byte-order mark) and never convert a file's encoding on their own, so nothing was written. If the file is text, make the change with a shell command that reads and writes it in its own encoding (iconv, or PowerShell Get-Content/Set-Content -Encoding${DAMAGED_UTF8_COMMAND_HINT}) and keeps its other bytes, or ask the user whether to convert it to UTF-8 or repair it first. To replace the whole file with new UTF-8 text anyway, delete it first, then Write it.
