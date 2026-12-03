<!--
name: "Data: SDK interrupt response turn field"
description: "Reports whether a Stop interrupted the turn, found it idle, or left it alone because it didn't cover the current message"
ccVersion: "2.1.335"
-->
@internal Present when the answering CLI read the request's for_user_message_uuids, or with 'spared' as below. 'stopped': handled; the turn under way was aborted, or the interrupt was latched for pending work. 'idle': handled; no turn was under way and it latched for nothing. 'spared': the Stop reached no message of the current turn, so that turn and the messages in the queue go on. Its other steps, such as ending background agents or cancelling messages sent again, may still have been taken. A claude-code-server worker also answers 'spared' to a Stop with no names that may be a copy of one meant for the turn that the previous worker left unfinished. A named message listed in still_queued still waits, whatever the value.
