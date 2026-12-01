<!--
name: "System Reminder: Auto mode couldn't parse tool input"
description: "Explains why auto mode gave no verdict and tells Claude to correct malformed input instead of retrying it unchanged"
ccVersion: "2.1.332"
variables:
  - "SAFETY_CLASSIFIER_NAME"
  - "SAFETY_CHECK_STATUS_NOTE"
  - "CANNOT_DETERMINE_SAFETY_TEXT"
  - "TOOL_NAME"
-->
${SAFETY_CLASSIFIER_NAME} gave no verdict${SAFETY_CHECK_STATUS_NOTE}${CANNOT_DETERMINE_SAFETY_TEXT}${TOOL_NAME}. This is not a judgment about the action, and it is not transient: the same input will get the same answer, so don't repeat the call as-is. Write the input again, well-formed: where a field takes an object or a list, pass it as itself, not as a string, and close each brace and bracket exactly once. The check also can't read a lone surrogate, a number too large for a double, or nesting deeper than 1,024 levels. If the call needs one of these, or the rewritten call gets this answer too, continue with other tasks that don't require it and tell the user that auto mode could not evaluate it. 
