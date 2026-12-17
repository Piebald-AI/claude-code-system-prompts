<!--
name: "System Reminder: Read result for an unsupported text encoding"
description: "Explains a non-text or unsupported-encoding read result and adds the replacement-character note only for invalid UTF-8."
ccVersion: "2.1.350"
variables:
  - "FILE_ENCODING_STATUS"
  - "IS_INVALID_UTF8"
-->
[This file ${FILE_ENCODING_STATUS}.${IS_INVALID_UTF8?" Its undecodable bytes show above as U+FFFD.":""} Edit and Write will refuse it: to change it, use a shell command that keeps its encoding and other bytes, or ask the user whether to convert it to UTF-8 or repair it.]
