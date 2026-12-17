<!--
name: "Data: SDK result next_turn_queued field"
description: "Explains when a remote result signals that a queued command will start the next turn, even when the command isn't from the user."
ccVersion: "2.1.350"
-->
@internal A hint, sent only when true and only on a remote session's results: the worker keeps its reported turn open after this result, because a queued command is to start the next turn. Unlike queued_turn_count, which counts only a person's messages, any sender's command sets it (another session, a task notification). The command can still be held or taken back. Absent on a failed, stopped or cut turn and from older versions, and an absent key never means that no turn follows.
