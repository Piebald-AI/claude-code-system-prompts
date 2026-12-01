<!--
name: "Data: SDK user message local_command_run field"
description: "Identifies CLI-written user messages that carry local command output, including how model switches label their arguments"
ccVersion: "2.1.333"
-->
@internal Output only, and to be read only on a message the CLI wrote, never on one another client of the session posted: on a session event, only where its `source` is `worker`. On a user-role message that holds what a local command printed, the command that printed it, in the same shape as on an assistant message. Such a message is no prompt and starts no turn by itself, though the command may then call the model. `args` is empty, except on a model switch that a host caused (`set_model`, `apply_flag_settings`), where `command` is `model`. There `args` is a label, not the model that runs: the name the host asked for (`default`, an alias, an id); on an `apply_flag_settings` that named no model or a blocked one, the model the session moved to; empty if the name is over 128 characters or has a character no model id has. Absent from older CLIs and on a message rebuilt from a stored session, so absence proves nothing.
