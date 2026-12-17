<!--
name: "System Reminder: Joined user message timestamp"
description: "Identifies a message's position, optional line range and UTC timestamp when several messages join the turn's prompt."
ccVersion: "2.1.350"
variables:
  - "MESSAGE_POSITION"
  - "MESSAGE_LINE_RANGE_SUFFIX"
  - "UTC_WEEKDAY"
  - "UTC_TIMESTAMP"
-->
Message ${MESSAGE_POSITION} of those joined in this turn's prompt${MESSAGE_LINE_RANGE_SUFFIX} was sent at ${UTC_WEEKDAY} ${UTC_TIMESTAMP} UTC.
