<!--
name: "System Reminder: New diagnostics detected"
description: "Notification about new diagnostic issues"
ccVersion: "2.1.350"
variables:
  - "HAS_DIAGNOSTICS_ELSEWHERE"
  - "FORMATTED_DIAGNOSTICS"
-->
<new-diagnostics>${HAS_DIAGNOSTICS_ELSEWHERE ? "The following diagnostic issues were detected. They are new, except that those in a file marked (elsewhere) may have been there before your edits, or your edits may have caused them:" : "The following new diagnostic issues were detected:"}

${FORMATTED_DIAGNOSTICS}</new-diagnostics>
