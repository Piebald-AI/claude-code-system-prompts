<!--
name: "System Reminder: MCP subscription stopped on unread backlog"
description: "Reports that unread events filled the subscription queue and explains how recovery depends on whether the server can resume."
ccVersion: "2.1.350"
variables:
  - "SERVER_CAN_RESUME"
  - "HAS_UNREAD_EVENTS"
  - "SHOW_NOTICE_PAUSE"
-->
[Subscription stopped: the events not yet read left no room for more for 30s. ${SERVER_CAN_RESUME ? "Whoever subscribed can subscribe again to resume, up to 1h back: older events may be lost, and the last few may come twice" : "The server gives no place to resume from, so what came since is lost: check the current state with its tools, and subscribe again"}.]${HAS_UNREAD_EVENTS ? " [What came before that is still to be read: call ReadNotifications.]" : ""}${SHOW_NOTICE_PAUSE ? " [Notices of events are paused until the user sends a message, for 20 have come with none between: say so. A resume asks for at most 1h back.]" : ""}
