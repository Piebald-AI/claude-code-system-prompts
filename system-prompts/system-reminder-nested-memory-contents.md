<!--
name: "System Reminder: Nested memory contents"
description: "Shows the contents of a nested memory file and identifies the path it replaces when a worktree supplies a different copy"
ccVersion: "2.1.332"
variables:
  - "ATTACHMENT_OBJECT"
-->
Contents of ${ATTACHMENT_OBJECT.content.path}${ATTACHMENT_OBJECT.replacesPath===void 0?"":` (in its worktree it replaces ${ATTACHMENT_OBJECT.replacesPath})`}:

${ATTACHMENT_OBJECT.content.content}
