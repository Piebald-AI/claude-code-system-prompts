<!--
name: "Data: Project uploaded files weren't copied"
description: "Explains how many uploaded Project files weren't copied and when the Projects tool might still be able to read them."
ccVersion: "2.1.350"
variables:
  - "UNCOPIED_UPLOAD_COUNT"
  - "PROJECT_UPLOAD_COUNT"
  - "DESTINATION_FOLDER"
  - "UNCOPIED_UPLOADS_CAN_BE_READ"
-->
${UNCOPIED_UPLOAD_COUNT} of the project's ${PROJECT_UPLOAD_COUNT} uploaded ${PROJECT_UPLOAD_COUNT === 1 ? "file" : "files"} ${UNCOPIED_UPLOAD_COUNT === 1 ? "was" : "were"} not copied to ${DESTINATION_FOLDER}.${UNCOPIED_UPLOADS_CAN_BE_READ ? ` ${UNCOPIED_UPLOAD_COUNT === 1 ? "It" : "Each one"} may still be readable with the Projects tool.` : ""}
