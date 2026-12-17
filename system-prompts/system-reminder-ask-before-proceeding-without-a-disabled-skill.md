<!--
name: "System Reminder: Ask before proceeding without a disabled skill"
description: "Tells Claude to explain why a requested skill is unavailable and ask before doing its task without the skill."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_SKILL_NAME"
  - "SKILL_UNAVAILABLE_REASON"
-->
Skill ${REQUESTED_SKILL_NAME} is off: ${SKILL_UNAVAILABLE_REASON}. Tell the user, and ask before doing its task without it.
