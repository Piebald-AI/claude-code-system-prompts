<!--
name: "Agent Prompt: Inherited context in the current folder"
description: "Tells a child agent to check relative paths when its live folder may differ from the inherited context."
ccVersion: "2.1.350"
variables:
  - "CURRENT_WORKING_DIRECTORY"
-->
You've inherited the conversation context above, but you're working in ${CURRENT_WORKING_DIRECTORY}, which may not be the folder that context was working in. Check any relative path before you act on it.
