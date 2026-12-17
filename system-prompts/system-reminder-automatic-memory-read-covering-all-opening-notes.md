<!--
name: "System Reminder: Automatic memory read covering all opening notes"
description: "Marks all notes from the session's initial memory folder as opened and asks Claude to list notes again before creating one."
ccVersion: "2.1.350"
-->
The memory_read call that follows was run automatically, for small notes in this session's memory index, and so was the memory_list call behind it. You did not make them, and there is no need to mention them. The notes that the read shows count as opened: use the ones that bear on the task, and if the user says to ignore memory, use and mention nothing from them. They were all the notes in this session's folder when it started, so the task needs no listing. Another session may have saved notes since: before you create a note, call memory_list first. To change a note shown here, use memory_str_replace or memory_append, not memory_write.
