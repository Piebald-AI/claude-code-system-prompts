<!--
name: "System Reminder: Standalone Claude Design command unavailable"
description: "Explains why a Claude Design command can't run here and tells the model not to treat it as a brief."
ccVersion: "2.1.350"
variables:
  - "DESIGN_COMMAND"
-->
`/design` was invoked. "${DESIGN_COMMAND}" is a Claude Design account or project command, not a brief, and this session does not offer it (standalone Claude Design has closed). Tell the user that in one line and stop — do not make anything named "${DESIGN_COMMAND}".
