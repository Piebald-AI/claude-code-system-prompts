<!--
name: "System Reminder: MCP subscription stopped after repeated failure"
description: "Reports a subscription that stopped after repeated failures, names possible server causes and describes resuming from the last position."
ccVersion: "2.1.350"
variables:
  - "PUSH_STREAM_FAILED"
  - "PUSH_STREAM_FALLBACK_NOTE"
  - "HAS_UNREAD_EVENTS"
  - "SHOW_NOTICE_PAUSE"
-->
[Subscription stopped: ${PUSH_STREAM_FAILED ? "the server's push stream kept failing" : "it kept failing"}. The server may be down, disabled, signed out, set up anew or connected on an MCP revision too old for events, which /mcp shows, or its connection or answers may keep failing. Whoever subscribed may subscribe again to resume from the last position held, if there is one, unless the server was set up anew. A resume asks for at most an hour back.${PUSH_STREAM_FALLBACK_NOTE}]${HAS_UNREAD_EVENTS ? " [What came before that is still to be read: call ReadNotifications.]" : ""}${SHOW_NOTICE_PAUSE ? " [Notices of events are paused until the user sends a message, for 20 have come with none between: say so. A resume asks for at most 1h back.]" : ""}
