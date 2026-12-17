<!--
name: "System Reminder: Artifact version read refused by the server"
description: "Tells Claude not to retry reading a version of an artifact that the server refuses to this session and directs the user to open it in a browser."
ccVersion: "2.1.350"
variables:
  - "ARTIFACT_SLUG"
-->
Artifact ${ARTIFACT_SLUG}: the server refuses this Claude session this artifact, so none of its versions can be read here. Do not retry; tell the user to open it in a browser.
