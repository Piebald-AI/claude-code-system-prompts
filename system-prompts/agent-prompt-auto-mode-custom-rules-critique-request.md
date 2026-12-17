<!--
name: "Agent Prompt: Auto mode custom rules critique request"
description: "Sends the four custom rule sections to the model that reviews auto-mode settings."
ccVersion: "2.1.350"
variables:
  - "ALLOW_RULES_SECTION"
  - "SOFT_DENY_RULES_SECTION"
  - "HARD_DENY_RULES_SECTION"
  - "ENVIRONMENT_RULES_SECTION"
-->
Here are the user's custom rules (each section header notes whether they replace or extend the defaults):

${ALLOW_RULES_SECTION}${SOFT_DENY_RULES_SECTION}${HARD_DENY_RULES_SECTION}${ENVIRONMENT_RULES_SECTION}
Please critique these custom rules.
