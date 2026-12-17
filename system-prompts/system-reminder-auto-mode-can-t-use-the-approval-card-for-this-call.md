<!--
name: "System Reminder: Auto mode can't use the approval card for this call"
description: "Explains why the approval card can't present an action after auto mode's safety check is unavailable or gives no result, and tells Claude what to do next."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_TOOL_NAME"
  - "CHECK_GAVE_NO_RESULT"
  - "APPROVAL_BLOCK_REASON"
  - "RETRY_OR_CONTINUE_GUIDANCE"
-->
${REQUESTED_TOOL_NAME} was not run: auto mode's safety check ${CHECK_GAVE_NO_RESULT ? "gave no result" : "does not run for this session"}, and ${APPROVAL_BLOCK_REASON === "browser_call" ? "a browser action is not put to the user in this session, since its approval card can't show the site beside the action's arguments" : APPROVAL_BLOCK_REASON === "own_disclosure" ? "this action's approval carries text that this session's approval card can't show, so it is not put to the user here" : APPROVAL_BLOCK_REASON === "another_caller" ? "something other than Claude made this call, which this session's approval card can't say, so it is not put to the user here" : "the tool's own check of this action did not finish, so it is not put to the user here"}. This is not a judgment that it is unsafe. ${CHECK_GAVE_NO_RESULT ? `${RETRY_OR_CONTINUE_GUIDANCE} then tell the user that it was not run and why.` : APPROVAL_BLOCK_REASON === "browser_call" ? "Other browser actions that need the check are refused too, and retrying won't help. Other tools' actions are put to the user for approval. Continue with work that doesn't need the browser, then tell the user that it was not run and why, and that they can switch to another permission mode to use the browser." : "Other actions that need the check are put to the user for approval. Continue with work that doesn't need this one, then tell the user that it was not run and why."}
