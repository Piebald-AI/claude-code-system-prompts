<!--
name: "Data: SDK initialize response work_in_flight field"
description: "Reports background task and session cron activity at connection time, with the cron list and process busy state when available."
ccVersion: "2.1.350"
-->
@internal How many background tasks and session cron jobs (CronCreate, ScheduleWakeup, /loop) are in flight at connect time: the lengths of the two lists that a Stop hook's input would carry, so neither durable cron jobs nor a post-turn memory pass is counted. `session_cron_list`: the second of them, so that the host can show the jobs before the next Stop hook; absent on a CLI that predates it. `busy`: the process is doing, or is about to do, something else that its end would cut short, whatever session_state says: a turn, a queued or held message, a client's `!` command, a checked MCP call, a running async hook, a wake-up that has fired and is not queued yet. Lets a host that attaches to an already-running CLI weigh whether ending the process would lose work. Absent on a CLI that predates it and from a responder that is not the session's own process, which says nothing.
