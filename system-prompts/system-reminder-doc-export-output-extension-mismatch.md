<!--
name: "System Reminder: doc_export output extension mismatch"
description: "Explains that an export didn't write because the destination's extension doesn't match the requested format."
ccVersion: "2.1.350"
variables:
  - "OUTPUT_PATH"
  - "FORMAT_EXTENSIONS"
  - "PROJECT_DESTINATION_HINT"
-->
doc_export wasn't run because ${OUTPUT_PATH} doesn't end in an extension of the format that `to` names (${FORMAT_EXTENSIONS}). Nothing was written. Write to an ordinary document in the project folder${PROJECT_DESTINATION_HINT}.
