<!--
name: "System Reminder: McpEvents subscription already running"
description: "Tells Claude which task already follows the same events and when it can stop that subscription to start a new one."
ccVersion: "2.1.350"
variables:
  - "EXISTING_TASK_ID"
  - "STOP_SUBSCRIPTION_INSTRUCTION"
-->
Not subscribed: task ${EXISTING_TASK_ID} already follows these events in this session. ${STOP_SUBSCRIPTION_INSTRUCTION} it first to subscribe anew.
