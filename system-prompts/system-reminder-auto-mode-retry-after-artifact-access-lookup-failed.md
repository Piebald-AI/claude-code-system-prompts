<!--
name: "System Reminder: Auto mode retry after artifact access lookup failed"
description: "Explains why a review without artifact ownership or sharing information isn't used."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "REVIEWER_LABEL"
  - "LOOKUP_ANSWER"
  - "LOOKUP_ERROR_CODE"
-->
This is not a judgement against ${TOOL_NAME}. Repeat the identical ${TOOL_NAME} call once now; it will be reviewed afresh. (${REVIEWER_LABEL} reviewed this call, but Claude Code could not look up whose artifact this is or who can see it${LOOKUP_ANSWER==="other_organization"?" — it is in another of the user's organizations, or one they are no longer part of, which this login cannot open; looking it up again from this login fails the same way —":LOOKUP_ANSWER==="not_found"?" — the lookup got HTTP 404: no such artifact, or not one this account can open —":LOOKUP_ERROR_CODE!==undefined?` (lookup failed: ${LOOKUP_ERROR_CODE}),`:","} so that review is not relied on.)
