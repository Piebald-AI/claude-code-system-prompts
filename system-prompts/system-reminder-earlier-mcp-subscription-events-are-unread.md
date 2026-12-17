<!--
name: "System Reminder: Earlier MCP subscription events are unread"
description: "Adds a ReadNotifications pointer to an MCP event notice when delivery has older unread events."
ccVersion: "2.1.350"
variables:
  - "EVENT_NOTICE"
-->
${EVENT_NOTICE} [What came before that is still to be read: call ReadNotifications.]
