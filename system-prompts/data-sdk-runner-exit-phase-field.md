<!--
name: "Data: SDK runner_exit phase field"
description: "Distinguishes a session process that never started from one that started and exited."
ccVersion: "2.1.350"
-->
@internal 'setup' when the self-hosted runner's session process never started (claude-code-server also sends it for a thread that died at any point), 'run' when it exited.
