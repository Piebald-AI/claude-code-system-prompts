<!--
name: "Data: SDK user message wakeup_source field"
description: "Marks a CLI-written echo of a scheduled slash command so a host can distinguish it from a message the user typed"
ccVersion: "2.1.334"
-->
@internal Output only, and to be read only on a message the CLI wrote, never on one another client of the session posted: on a session event, only where its `source` is `worker`. On the echo that starts the turn of a `/` command that the session's own scheduler ran, with the values of `command_lifecycle.wakeup_source`, so that a host can say that nobody typed it. A fire of plain text has an echo only for the VS Code panel (`wakeup_prompt`). Other echoes, a stored session's other rows, the terminal's Remote Control mirror and older CLIs leave it out, so absence proves nothing.
