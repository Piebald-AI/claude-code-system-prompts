<!--
name: "System Reminder: Artifact content unavailable through the session gateway"
description: "Explains that an Artifact read passed its permission check but the session gateway couldn’t return the contents."
ccVersion: "2.1.350"
variables:
  - "ARTIFACT_SLUG"
  - "GATEWAY_FAILURE_REASON"
  - "OTHER_ORGANIZATION_NOTE"
-->
Artifact ${ARTIFACT_SLUG}: the session gateway couldn't serve the artifact's content (${GATEWAY_FAILURE_REASON}). Your access to the artifact itself is fine (the permission check passed)${OTHER_ORGANIZATION_NOTE}
