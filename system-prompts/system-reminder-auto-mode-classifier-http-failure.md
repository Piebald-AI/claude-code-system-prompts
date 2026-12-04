<!--
name: "System Reminder: Auto mode classifier HTTP failure"
description: "Tells Claude to retry the unchanged action once after a classifier HTTP error, then do work that needs no review or report the block"
ccVersion: "2.1.337"
variables:
  - "AUTO_MODE_CLASSIFIER_MODEL_NAME"
  - "HTTP_STATUS_CODE"
  - "AUTO_MODE_NO_VERDICT_NOTE"
  - "TOOL_NAME"
  - "BUILD_CLASSIFIER_PROVIDER_GUIDANCE_FN"
-->
The request to ${AUTO_MODE_CLASSIFIER_MODEL_NAME} failed with HTTP ${HTTP_STATUS_CODE}${AUTO_MODE_NO_VERDICT_NOTE}${TOOL_NAME}. This is not a judgment that the action is unsafe, so don't rework the action to get around it. Try this action again once, as-is. If it is denied the same way again, stop retrying. Other actions that need this check will most likely be denied too, so continue with work that needs no review. If there is none, or this action is essential, stop and tell the user that auto mode could not evaluate it because the request to ${AUTO_MODE_CLASSIFIER_MODEL_NAME} failed with HTTP ${HTTP_STATUS_CODE}. Also tell them that ${BUILD_CLASSIFIER_PROVIDER_GUIDANCE_FN(AUTO_MODE_CLASSIFIER_MODEL_NAME)} or, where the Claude desktop app chooses the session's models, choose another model in its Auto mode classifier model setting. 
