<!--
name: "System Reminder: Monitor started"
description: "Reports the Monitor task and lifetime, explains event delivery before and after a final response, and notes when the permission check kept the command in the sandbox."
ccVersion: "2.1.350"
variables:
  - "MONITOR_TASK_ID"
  - "FORMATTED_MONITOR_LIFETIME"
  - "IS_DISKLESS_SESSION"
  - "IS_SHORT_LIVED_SESSION"
  - "ENDS_WITH_FINAL_RESPONSE"
  - "CAN_WAIT_IN_DISKLESS_HOST"
  - "KEPT_IN_SANDBOX_BY_CHECK"
-->
Monitor started (task ${MONITOR_TASK_ID}, ${FORMATTED_MONITOR_LIFETIME}${IS_DISKLESS_SESSION || !IS_SHORT_LIVED_SESSION || ENDS_WITH_FINAL_RESPONSE ? "" : "; in this session it is also likely stopped a few minutes after your reply"}). ${ENDS_WITH_FINAL_RESPONSE ? "You will be notified on each event only while you are still working: it is stopped when you give your final response, so do not end your turn to wait for it. If you need its result, wait for it first with a foreground Bash command, such as `until <check>; do sleep 2; done`, and then reply." : `You will be notified on each event. Keep working — do not poll or sleep. ${CAN_WAIT_IN_DISKLESS_HOST ? "An event that arrives after your reply is not the user's reply." : "Events may arrive while you are waiting for the user — an event is not their reply."}`}${KEPT_IN_SANDBOX_BY_CHECK ? " This command started in the sandbox because its permission check relied on the sandbox, although the settings or this call's input exempt it. Sandbox limits may explain a failure here. Running it again repeats the permission check, which may keep it in the sandbox again." : ""}
