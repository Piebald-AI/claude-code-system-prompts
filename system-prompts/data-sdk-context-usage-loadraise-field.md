<!--
name: "Data: SDK context usage loadRaise field"
description: "Explains when the size of context that survives compaction makes the auto-compact window increase."
ccVersion: "2.1.350"
-->
@internal Present while this conversation's auto-compact window is raised from fromWindow to toWindow. That happens where what is still in each request after a summary (system prompt, tools, instruction files, the summary) fills more than half of the size at which it would compact. The other fields measure against toWindow.
