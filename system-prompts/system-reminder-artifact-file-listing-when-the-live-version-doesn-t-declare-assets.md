<!--
name: "System Reminder: Artifact file listing when the live version doesn't declare assets"
description: "Explains why the live assets listing would fail and when individually named assets may still be readable."
ccVersion: "2.1.350"
variables:
  - "USES_CONSOLIDATED_ARTIFACT_ACTIONS"
-->
As of this listing its live version does not declare the assets capability, so ${USES_CONSOLIDATED_ARTIFACT_ACTIONS ? "action \"list\" with `scope: \"assets\"`" : "action \"list_assets\""} on it would be refused. If the task needs its assets: files stored under an earlier version may still be there, ones its page, files or data name (_blob/<id>) can be read by id, once each, and the user should hear that its assets were not listed.
