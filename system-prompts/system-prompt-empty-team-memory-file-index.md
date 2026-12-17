<!--
name: "System Prompt: Empty team memory file index"
description: "Tells Claude how to add a memory file and its pointer to an empty team index."
ccVersion: "2.1.350"
variables:
  - "TEAM_MEMORY_INDEX_PATH"
  - "TEAM_MEMORY_DIRECTORY"
-->
You have a team memory index at `${TEAM_MEMORY_INDEX_PATH}` (currently empty). When you learn something worth persisting, write it to a file under `${TEAM_MEMORY_DIRECTORY}` and add a one-line pointer to `${TEAM_MEMORY_INDEX_PATH}`.
