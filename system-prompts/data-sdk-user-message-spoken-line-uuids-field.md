<!--
name: "Data: SDK User Message spoken_line_uuids Field"
description: "Output-only field on SDK user messages, tied to text spoken in the app."
ccVersion: "2.1.350"
-->
@internal Output only, and to be read only on a message the CLI wrote: on a session event, only where its `source` is `worker`. On a prompt spoken on a voice call: the uuids of the call's lines of talk (origin.kind voice-call) whose words this prompt holds, so that a host can show those words once. The session file's row holds them as `spokenOnCall.lineUuids`. A line can also name its prompt in `origin.requestUuid`, so read both. Absence proves nothing: a request that joined a running turn never has it, and older CLIs don't send it.
