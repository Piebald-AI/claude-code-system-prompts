<!--
name: "System Reminder: MCP send refused for a credential file name or folder"
description: "Explains why a file with a credential-related name or folder wasn’t sent and when the user can attach it themselves."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_FILE_PATH"
  - "CONNECTOR_LABEL"
  - "HOST_ATTACHMENT_OPTION"
  - "FILE_SEND_POLICY_NOTE"
-->
Cannot send ${FORMATTED_FILE_PATH}: its name or folder is one that credentials are kept under, so it is not sent to ${CONNECTOR_LABEL} on Claude's word alone. Tell the user it was not sent${HOST_ATTACHMENT_OPTION}. ${FILE_SEND_POLICY_NOTE}
