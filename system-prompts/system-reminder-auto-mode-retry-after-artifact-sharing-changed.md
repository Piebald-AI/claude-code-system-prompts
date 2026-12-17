<!--
name: "System Reminder: Auto mode retry after artifact sharing changed"
description: "Requests a new review when the artifact's sharing state or the available facts about it changed."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "REVIEWER_LABEL"
  - "ARTIFACT_FACTS_NOW"
-->
This is not a judgement against ${TOOL_NAME}. Repeat the identical ${TOOL_NAME} call once now; it will be reviewed against the artifact's current state. (${REVIEWER_LABEL} reviewed it against this artifact's sharing state as it stood a moment ago — whose artifact it is, who it is shared with, whether its viewers see changes live, or a watch the user stopped — and that state, or what Claude Code knows of it, has since changed, so that review no longer applies.${ARTIFACT_FACTS_NOW?` It is now: ${ARTIFACT_FACTS_NOW}.`:""})
