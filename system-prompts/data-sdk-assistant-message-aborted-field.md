<!--
name: "Data: SDK assistant message aborted field"
description: "Describes the marker for an assistant message cut off before a normal completion. Present in both builds."
ccVersion: "2.1.350"
-->
True when this assistant message was truncated by an interrupt/abort or a broken stream: stop_reason was never received and the content may end mid-word. Absent on normally completed messages.
