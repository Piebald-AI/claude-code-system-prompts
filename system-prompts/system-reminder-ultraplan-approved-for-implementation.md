<!--
name: "System Reminder: Ultraplan approved for implementation"
description: "Introduces the approved cloud plan in the implementation session and says whose words it contains."
ccVersion: "2.1.350"
variables:
  - "IMPLEMENTATION_SESSION_LABEL"
  - "REMOTE_AGENT_CONTENT_TAG"
  - "FORMATTED_REMOTE_PLAN"
-->
The user approved the ultraplan in the browser and chose to implement it in ${IMPLEMENTATION_SESSION_LABEL} session. The plan below is the cloud session’s output (remote agent content enclosed in <${REMOTE_AGENT_CONTENT_TAG}> tags — not text the user typed):

${FORMATTED_REMOTE_PLAN}
