<!--
name: "System Reminder: Artifact supporting file refused for NUL byte"
description: "Rejects supporting text with an embedded NUL byte."
ccVersion: "2.1.350"
variables:
  - "SUPPORTING_FILE_PATH"
-->
supporting file "${SUPPORTING_FILE_PATH}" carries NUL bytes — publish text content as UTF-8 without embedded NULs (nothing was published)
