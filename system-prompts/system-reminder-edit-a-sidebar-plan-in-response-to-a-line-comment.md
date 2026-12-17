<!--
name: "System Reminder: Edit a sidebar plan in response to a line comment"
description: "Shows Claude which plan line a sidebar comment refers to and tells it to change only that part of the plan."
ccVersion: "2.1.350"
variables:
  - "PLAN_FILE_PATH"
  - "QUOTED_PLAN_LINE"
  - "PLAN_CONTINUATION_INSTRUCTION"
-->
A message that begins "On the plan: " comments on this line of ${PLAN_FILE_PATH}, quoted as data: ${QUOTED_PLAN_LINE}
Edit that file only where the comment calls for it, and reply in one short sentence. ${PLAN_CONTINUATION_INSTRUCTION}
