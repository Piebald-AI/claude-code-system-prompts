<!--
name: "System Reminder: Artifact type agent delegation exception"
description: "Explains when working on an eligible Artifact type permits the main model to delegate to an agent."
ccVersion: "2.1.350"
variables:
  - "DELEGATION_TOOL_NAME"
  - "ARTIFACT_TYPE"
-->
The ${DELEGATION_TOOL_NAME} tool's rule against spawning agents unless the user asks has an exception for artifacts of type ${ARTIFACT_TYPE}. For work that the user asked for on one, you may run agents without being asked, unless the user says not to or you are a subagent.
