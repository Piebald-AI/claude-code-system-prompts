<!--
name: "System Reminder: Older Project document timestamps"
description: "Explains why first-save dates can't decide which of two older documents is current."
ccVersion: "2.1.350"
-->
created_at is the day of the first save. Edits before December 5, 2026 left no updated_at, so created_at alone cannot show which of two older docs is current. If they disagree, ask the user which is right.
