<!--
name: "Data: SDK summary_ends_in_waiting_note field"
description: "Marks the last line of an individual subagent task summary as the note that the subagent is still waiting on work"
ccVersion: "2.1.336"
-->
@internal The last line of `summary`, ignoring trailing whitespace, is Claude Code's own note that the subagent has not reported yet: it waits on its own background work. Sent only as true, and each notification's mark applies only to its own summary. A host can show the task as still waiting, and the text without that line: a warning or another note can stand above it. A stop of the waiting task, or a wake that Claude Code gives up, can come as `task_updated` alone. Never beside `waiting_on_agents`: that pass has no note. Absent: the summary does not end in the note, or the build is too old to send this member.
