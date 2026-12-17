<!--
name: "System Reminder: Hook agent tool needs review"
description: "Explains why a tool needing its own review was refused and tells the hook agent to give a verdict without it."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
A hook agent can't use ${TOOL_NAME} here, because this tool's calls need a review that a hook agent's calls don't get. Give your verdict without this tool.
