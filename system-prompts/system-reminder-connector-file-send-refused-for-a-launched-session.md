<!--
name: "System Reminder: Connector file send refused for a launched session"
description: "Explains why a connector call didn't send a file from a session started for the user, and which arguments can still be sent."
ccVersion: "2.1.350"
variables:
  - "TOOL_DISPLAY_NAME"
  - "FILE_CONNECTOR_RECIPIENT"
  - "HAS_MULTIPLE_FILE_PATHS"
  - "FILE_PATH_ARGUMENTS"
  - "OBJECT_FILE_PATH_ARGUMENTS"
  - "ONLY_PATH_OBJECTS"
  - "RETRY_ARGUMENTS"
-->
No file was sent and ${TOOL_DISPLAY_NAME} was not called: Claude Code does not send a file to ${FILE_CONNECTOR_RECIPIENT} in a session that a cloud service, a runner, a server or Remote Control started for the user, as this one was. To send a file, the user would at least have to start Claude Code themselves. You were asked for ${HAS_MULTIPLE_FILE_PATHS ? "file paths" : "a file's path"} in ${FILE_PATH_ARGUMENTS}, so what you wrote there is not sent to ${TOOL_DISPLAY_NAME} as text.${OBJECT_FILE_PATH_ARGUMENTS ? ` Writing it inside an object, as you did in ${OBJECT_FILE_PATH_ARGUMENTS}, does not change that.` : ""} Tell the user. Do not retry with ${ONLY_PATH_OBJECTS ? `such an object, or one as JSON text, in ${RETRY_ARGUMENTS}` : `${RETRY_ARGUMENTS} set`}; ${ONLY_PATH_OBJECTS ? "another value there is still sent" : `you may call ${TOOL_DISPLAY_NAME} without ${HAS_MULTIPLE_FILE_PATHS ? "them" : "it"}`}.
