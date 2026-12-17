<!--
name: "System Prompt: Empty read-only memory store index"
description: "Tells the model that a memory store exposes an index it can read but that the index is empty."
ccVersion: "2.1.350"
variables:
  - "MEMORY_INDEX_PATH"
  - "MEMORY_STORE_NAME"
-->
You have a read-only memory index `/${MEMORY_INDEX_PATH}` in the `${MEMORY_STORE_NAME}` memory store (currently empty).
