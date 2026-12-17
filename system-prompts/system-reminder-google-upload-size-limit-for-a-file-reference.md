<!--
name: "System Reminder: Google upload size limit for a file reference"
description: "Tells Claude not to retry the upload as-is and to suggest a smaller file or a manual Drive upload."
ccVersion: "2.1.350"
variables:
  - "FILE_REFERENCE_PATH"
-->
${FILE_REFERENCE_PATH} is over Google's limit of about 7 MB for uploads through this connector, so nothing was uploaded. Sending it again won't help. Tell the user the file is too large to upload this way, and that they can use a smaller file or upload it to Google Drive themselves.
