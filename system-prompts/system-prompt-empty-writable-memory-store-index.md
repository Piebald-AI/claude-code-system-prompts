<!--
name: "System Prompt: Empty writable memory store index"
description: "Tells Claude how to add its first memory document and one-line index pointer in an empty writable store."
ccVersion: "2.1.350"
variables:
  - "MEMORY_INDEX_PATH"
  - "MEMORY_STORE_NAME"
-->
You have a memory index `${MEMORY_INDEX_PATH}` in the `${MEMORY_STORE_NAME}` memory store (currently empty). When you learn something worth persisting, save it as a document with memory_write, then create `${MEMORY_INDEX_PATH}` with memory_write to hold its one-line pointer.
