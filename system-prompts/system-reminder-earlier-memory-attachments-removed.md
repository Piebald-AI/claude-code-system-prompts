<!--
name: "System Reminder: Earlier memory attachments removed"
description: "Tells Claude that earlier memory attachments were removed and to read a file again before relying on it"
ccVersion: "2.1.332"
variables:
  - "DISPLAYED_MEMORY_PATHS"
  - "IS_SINGLE_MEMORY_FILE"
  - "REMOVED_MEMORY_PATHS"
  - "UNDISPLAYED_MEMORY_FILE_COUNT"
  - "PLURALIZE_FN"
  - "MEMORY_REMOVAL_REASON"
-->
${DISPLAYED_MEMORY_PATHS.length===0?IS_SINGLE_MEMORY_FILE?"A memory file attached earlier in this conversation":`${REMOVED_MEMORY_PATHS.length} memory files attached earlier in this conversation`:UNDISPLAYED_MEMORY_FILE_COUNT>0?`${DISPLAYED_MEMORY_PATHS.join(", ")} and ${UNDISPLAYED_MEMORY_FILE_COUNT} more memory ${PLURALIZE_FN(UNDISPLAYED_MEMORY_FILE_COUNT,"file")} attached earlier in this conversation`:DISPLAYED_MEMORY_PATHS.length>1?`${DISPLAYED_MEMORY_PATHS.slice(0,-1).join(", ")} and ${DISPLAYED_MEMORY_PATHS.at(-1)}, attached earlier in this conversation,`:`${DISPLAYED_MEMORY_PATHS[0]}, attached earlier in this conversation,`} ${MEMORY_REMOVAL_REASON}. ${IS_SINGLE_MEMORY_FILE?"Its":"Their"} attached text has been removed from this conversation; anything else shown of ${IS_SINGLE_MEMORY_FILE?"it":"them"} earlier is out of date; do not rely on it. A memory_read of a file's path shows it if it still exists.
