<!--
name: "System Reminder: MCP cannot forward a local-file object"
description: "Stops a connector call when its local-file object would be forwarded as ordinary arguments without uploading the file."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "ARGUMENT_NAME"
  - "CONNECTOR_ENDPOINT_LABEL"
  - "ARGUMENT_REPAIR_HINT"
-->
No file was sent and ${TOOL_NAME} was not called: its argument ${ARGUMENT_NAME} holds an object with a local_file_path, and this call would have passed it straight to the ${CONNECTOR_ENDPOINT_LABEL}, with no file sent.${ARGUMENT_REPAIR_HINT}
