<!--
name: "Data: SDK can_use_tool provenance_prompt_line field"
description: "Tells hosts whether a mid-call WebFetch URL prompt used the session's one-at-a-time queue or was raised outside it."
ccVersion: "2.1.350"
-->
@internal Only on the URL prompt that WebFetch raises mid-call, when the session's web-fetch proxy refuses an address. Says whether the session's line of such prompts was on for this call. 'one_at_a_time' = on: the call took a turn in the line, so no other prompt of that line was up when this one was raised. 'all_at_once' = off: the call joined no line, and its prompt was raised without waiting. The session service recognizes the prompt by this field. Its value is for the host's logs.
