<!--
name: "System Reminder: CodeHost thread resolved"
description: "Confirms that CodeHost resolved the thread and flags an open task when a person still needs to mark it done."
ccVersion: "2.1.350"
variables:
  - "THREAD_HAS_OPEN_TASK"
-->
Resolved, as the user.${THREAD_HAS_OPEN_TASK ? " The thread still has an open task, which can block the merge until a person marks it done. Tell the user that." : ""}
