<!--
name: "Data: SDK initialize response remote_control_auto_enable field"
description: "Reports whether an explicit setting enables Remote Control at startup so IDE hosts can match the terminal interface."
ccVersion: "2.1.350"
-->
@internal Whether the CLI resolver says Remote Control should auto-enable at session start (an explicit setting only), so IDE hosts can mirror TUI behavior. Absent (older CLI) → treat as false.
