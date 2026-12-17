<!--
name: "System Reminder: Memory save refused after files were removed"
description: "Explains that a memory write based on old state didn’t run and tells Claude to wait for the updated memory before retrying."
ccVersion: "2.1.350"
variables:
  - "REMOVED_MEMORY_FILE_LIST"
  - "UPDATED_MEMORY_NOTE"
-->
This memory call was not run, because the memory you were shown is out of date. These files are no longer in this conversation's memory: ${REMOVED_MEMORY_FILE_LIST}. The current memory follows this result${UPDATED_MEMORY_NOTE}, or a later one if this step has a browser or screen call. A save that is still right can be made again after that.
