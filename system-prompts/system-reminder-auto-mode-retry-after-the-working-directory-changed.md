<!--
name: "System Reminder: Auto mode retry after the working directory changed"
description: "Explains why a review of relative paths no longer applies after the session changes directories."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "REVIEWER_LABEL"
  - "ARTIFACT_FACTS_NOW"
-->
This is not a judgement against ${TOOL_NAME}. Repeat the identical ${TOOL_NAME} call once now; it will be reviewed afresh. (${REVIEWER_LABEL} reviewed this call's local paths as seen from the directory the session was in when this response began. The session has since changed directory, so a relative path in the call, or the working directory it saves into, now leads to a different file or folder from the one reviewed, and that review is not relied on. A repeated call reads relative paths from, and saves into, the directory the session is in now. If the call meant the earlier directory, send it with its relative paths made absolute (or, if it names no folder to save into, with an absolute out_dir) instead of repeating it unchanged.${ARTIFACT_FACTS_NOW?` This call publishes to ${ARTIFACT_FACTS_NOW}.`:""})
