<!--
name: "Data: Managed lockedEffortLevel setting"
description: "Explains how a managed effort lock takes priority over user choices and how model capabilities and effort caps still apply."
ccVersion: "2.1.350"
-->
Effort level that people cannot change: it applies instead of /effort, --effort, CLAUDE_CODE_EFFORT_LEVEL, effortLevel, and the effort of skills and agents. A lower maxEffortLevel in managed settings or --settings still applies, and a model without the level runs at the nearest one it has. CLAUDE_CODE_EXTRA_BODY is not covered. Use effortLevel for a starting value that people can change. Read from managed settings only.
