<!--
name: "System Reminder: Artifact watch ended at the trigger limit"
description: "Tells Claude which Artifact watch was removed to make room for a newer one and not to recreate it unasked."
ccVersion: "2.1.350"
variables:
  - "ARTIFACT_DISPLAY_NAME"
-->
The durable wake subscription for ${ARTIFACT_DISPLAY_NAME} ended: this session reached its limit of webhook triggers (10) and ended it to make room for a newer watch. This session will NOT be woken by activity on it. Do not watch or republish it again for this unless the user asks, and do not claim to be subscribed to it.
