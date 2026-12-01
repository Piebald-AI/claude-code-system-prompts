<!--
name: "System Reminder: Artifact deletion result"
description: "Distinguishes accepted erasure from completed deletion and tells Claude not to reuse the old Artifact link"
ccVersion: "2.1.333"
variables:
  - "ARTIFACT_DELETE_RESULT"
  - "ARTIFACT_URL"
-->
${ARTIFACT_DELETE_RESULT.already_gone===!0?`The Artifact at ${ARTIFACT_URL} was already deleted`:`Artifact ${ARTIFACT_DELETE_RESULT.erasing===!0?"removed":"deleted"}: ${ARTIFACT_URL}`}. Its link no longer works for anyone, ${ARTIFACT_DELETE_RESULT.erasing===!0?"and it cannot be restored. Its data may not be erased yet, and no further call is needed: tell the user that the delete was accepted, not that it has finished.":"its comments and version history are gone, and it cannot be restored."} Do not pass this url again — publishing the same file again creates a new Artifact at a new URL. If the user still wants the content, give it to them the way they asked (for example, the local file).
