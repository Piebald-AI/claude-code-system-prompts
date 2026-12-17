<!--
name: "Data: SDK interrupt cancel_loop_wakeups field"
description: "Explains which Stop requests cancel the pending self-paced loop wakeup without deleting cron jobs."
ccVersion: "2.1.350"
-->
@internal True: a Stop that also ends a self-paced /loop. The pending ScheduleWakeup is cancelled and starts no turn, as at the terminal's Esc; CronCreate jobs stay. Written only on a Stop that somebody asked for, never on an interrupt that a client sends of its own accord. Only the boolean true counts. Not read beside a Send now, on a Stop that names another turn and so does nothing (turn: 'spared'), or by the worker of a remote session. Older CLIs do not read it either: cancelled_loop_wakeups in the answer says that it was read.
