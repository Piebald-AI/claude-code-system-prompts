<!--
name: "System Reminder: Mid-turn user message timestamp"
description: "Identifies a newly arrived message by its position and UTC timestamp during a running turn."
ccVersion: "2.1.350"
variables:
  - "MESSAGE_POSITION"
  - "UTC_WEEKDAY"
  - "UTC_TIMESTAMP"
-->
Message ${MESSAGE_POSITION} of those that just came in was sent at ${UTC_WEEKDAY} ${UTC_TIMESTAMP} UTC.
