<!--
name: "System Reminder: Attached-machine command starts in a local folder"
description: "Explains why a command starting in a local folder wasn't sent to another machine and shows how to choose a folder on that machine."
ccVersion: "2.1.350"
variables:
  - "LOCAL_COMMAND_FOLDER"
  - "ATTACHED_MACHINE_NAME"
  - "ATTACHED_MACHINE_WORKING_FOLDER"
-->
The command starts with cd to "${LOCAL_COMMAND_FOLDER}", which is a folder of this session and may not exist on ${ATTACHED_MACHINE_NAME}. ${ATTACHED_MACHINE_NAME}'s folder is "${ATTACHED_MACHINE_WORKING_FOLDER}": start the command with cd to that instead, or to another folder of ${ATTACHED_MACHINE_NAME}. If you do mean that path on ${ATTACHED_MACHINE_NAME}, send the same call again. ${ATTACHED_MACHINE_NAME} was not contacted.
