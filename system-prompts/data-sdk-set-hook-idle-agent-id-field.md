<!--
name: "Data: SDK set_hook_idle agent_id field"
description: "Explains when an SDK hook idle notification is specific to an agent or applies to every thread."
ccVersion: "2.1.350"
-->
On PostToolUse, idle true covers this subagent alone, or the main thread where absent. Idle false, and either value on PostToolBatch, covers every thread.
