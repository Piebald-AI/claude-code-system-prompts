<!--
name: "System Reminder: Auto mode classifier HTTP failure"
description: "Tells Claude to retry the unchanged action once after a classifier HTTP error, then do work that needs no review or report the block"
ccVersion: "2.1.350"
variables:
  - "CLASSIFIER_MODEL_DISPLAY_NAME"
  - "HTTP_STATUS_CODE"
  - "TOOL_NAME"
  - "SHOW_CODE_READING_CLASSIFIER_NOTE"
-->
The request to ${CLASSIFIER_MODEL_DISPLAY_NAME} failed with HTTP ${HTTP_STATUS_CODE}, so auto mode cannot determine the safety of ${TOOL_NAME}. This is not a judgment that the action is unsafe, so don't rework the action to get around it. Try this action again once, as-is. If it is denied the same way again, stop retrying. Other actions that need this check will most likely be denied too, so continue with work that needs no review. If there is none, or this action is essential, stop and tell the user that auto mode could not evaluate it because the request to ${CLASSIFIER_MODEL_DISPLAY_NAME} failed with HTTP ${HTTP_STATUS_CODE}. Also tell them that whoever runs the gateway or provider account this session uses can check that requests for ${CLASSIFIER_MODEL_DISPLAY_NAME} get normal answers or, where the Claude desktop app chooses the session's models, choose another model in its Auto mode classifier model setting. ${SHOW_CODE_READING_CLASSIFIER_NOTE ? "Note: in this session reading files and searching code are judged as part of the call that makes them, so they wait on the classifier too." : ""}
