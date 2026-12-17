<!--
name: "Data: SDK interrupt response cancelled_loop_wakeups field"
description: "Named interrupt response count for cancelled pending self-paced loop wakeups, separate from the existing turn and send_now fields."
ccVersion: "2.1.350"
-->
@internal Present only when the answering CLI read the request's cancel_loop_wakeups: how many pending ScheduleWakeup timers it cancelled. Any value, 0 included, means that none was pending when it answered.
