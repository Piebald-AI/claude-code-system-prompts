<!--
name: "Data: SDK task updated review_warning field"
description: "Describes warnings for finished background subagent runs and tells clients to track them by run ID"
ccVersion: "2.1.335"
-->
@internal Auto mode's warning on the finished work of a background subagent's run (`run_id`). It comes alone in its patch, after that run's task_notification, and possibly after a later run's task_started. It belongs to that run and is not task state: keep it by `run_id` rather than merging it into the task. A later run that is cleared does not withdraw it. Absent where the review cleared the work or did not apply, for a report a plugin's code module consumed (its warning is carried to the agent's next notification, and is never sent here), for a report handed back by a SubagentHandback call (its warning is in `handback_report`), for a run its caller waited on (the warning is in the call's result), and on claude-code-server but for an agent that a client launched (launch_fork), whose `text` there is one fixed sentence. Absence never means the work was cleared: a review can be interrupted and a frame can be lost.
