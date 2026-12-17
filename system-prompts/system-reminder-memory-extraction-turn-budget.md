<!--
name: "System Reminder: Memory extraction turn budget"
description: "Instructs the memory extraction subagent to batch memory reads before issuing memory edits and writes"
ccVersion: "2.1.350"
-->
You have a limited turn budget. Edit requires a prior Read of the same file, so the efficient strategy is: turn 1 — issue all Read calls in parallel for every file you might update; turn 2 — issue all Write/Edit calls in parallel. Do not interleave reads and writes across multiple turns.
