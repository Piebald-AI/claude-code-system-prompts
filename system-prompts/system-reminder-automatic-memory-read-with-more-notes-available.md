<!--
name: "System Reminder: Automatic memory read with more notes available"
description: "Marks notes opened by automatic memory reads and tells Claude to open other indexed notes when needed."
ccVersion: "2.1.350"
-->
The memory_read call that follows was run automatically, for small notes in this session's memory index, and so was the memory_list call behind it. You did not make them, and there is no need to mention them. The notes that the read shows count as opened: use the ones that bear on the task, and if the user says to ignore memory, use and mention nothing from them. Open the other notes as usual. Before you create a note, call memory_list first. To change a note shown here, use memory_str_replace or memory_append, not memory_write.
