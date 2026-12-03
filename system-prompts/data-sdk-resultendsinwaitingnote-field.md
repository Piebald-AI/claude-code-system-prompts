<!--
name: "Data: SDK resultEndsInWaitingNote field"
description: "Marks a CLI-written subagent notice whose final result line says the subagent is still waiting on work"
ccVersion: "2.1.334"
-->
@internal Output only, and to be read only on a message the CLI wrote: on a session event, only where its `source` is `worker`. On a subagent's completion notice (origin.kind task-notification): the last line of its `<result>`, ignoring trailing whitespace, is Claude Code's own note that the subagent has not reported yet, as `summary_ends_in_waiting_note` says of the event's summary. The session file's row and attachment hold it under the same name. Absent says nothing of the text: for example, a hook may have rewritten the notice, it may have been joined to others or queued again, or the build may be too old to send this member.
