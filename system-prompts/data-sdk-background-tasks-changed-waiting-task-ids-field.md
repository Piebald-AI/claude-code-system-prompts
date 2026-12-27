<!--
name: "Data: SDK background_tasks_changed waiting_task_ids field"
description: "Describes the event's list of background subagents that will start again after their own background command ends or a Monitor they wait on reports an event."
ccVersion: "2.1.352"
-->
@internal Ids of the background subagents that are not in `tasks` and that this process will start again when a background command of their own has ended, or at the next event of a Monitor that they wait on before reporting. An id stays from the end of the subagent's turn, past the command's end, until `tasks` lists the subagent again. It leaves earlier if the subagent is stopped, or if that start is given up or denied. A change of this list emits the message. REPLACE semantics and per-process, like `tasks`; absent means none.
