<!--
name: "Data: SDK hook matcher contextOnly field"
description: "Documents when a host PostToolUse callback can supply context without delaying the next call."
ccVersion: "2.1.350"
-->
@internal PostToolUse only, and only from the process that owns the CLI's stdin. True says that these callbacks return additionalContext alone, so a next call may start without their answer (docs/hooks-runner-design.md). Ignored where onFailure is 'block', and by a CLI that predates the field.
