<!--
name: "System Reminder: Rapid context refill after compaction"
description: "Guides the model to read smaller excerpts after context fills again soon after compaction and explains when repeated refills end the turn."
ccVersion: "2.1.350"
-->
The context filled up again within 3 replies of the compaction before this one. If that came from a large file or a long output, read it in parts (with offset and limit, or a search) and keep outputs short. After 3 such refills in a row the turn is stopped.
