<!--
name: "System Reminder: TaskCreate batch parameters refused"
description: "Corrects the model when it tries to create multiple tasks in one TaskCreate call. Both builds contain the correction."
ccVersion: "2.1.350"
-->
TaskCreate creates ONE task per call and has no `tasks` or `todos` parameter. Call TaskCreate once per task, passing `subject` (a brief title) and `description` (what needs to be done) as top-level string parameters.
