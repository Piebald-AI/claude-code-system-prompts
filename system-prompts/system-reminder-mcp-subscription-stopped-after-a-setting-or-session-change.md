<!--
name: "System Reminder: MCP subscription stopped after a setting or session change"
description: "Reports why an MCP event subscription stopped and tells Claude whether there are unread events or paused notices."
ccVersion: "2.1.350"
variables:
  - "STOP_REASON"
  - "HAS_UNREAD_EVENTS"
  - "SHOW_NOTICE_PAUSE"
-->
${STOP_REASON === "switch" ? "[Subscription stopped: event subscriptions have been turned off in Claude Code, or are not allowed by the organization's policy, so none can be started for now.]" : STOP_REASON === "server" ? "[Subscription stopped: the MCP server has been disabled, or a policy now blocks it.]" : STOP_REASON === "account" ? "[Subscription stopped: the session has signed out, or in to another account.]" : "[Subscription stopped: the session has switched to a mode that bypasses permissions, and it was approved under one that asks.]"}${HAS_UNREAD_EVENTS ? " [What came before that is still to be read: call ReadNotifications.]" : ""}${SHOW_NOTICE_PAUSE ? " [Notices of events are paused until the user sends a message, for 20 have come with none between: say so. A resume asks for at most 1h back.]" : ""}
