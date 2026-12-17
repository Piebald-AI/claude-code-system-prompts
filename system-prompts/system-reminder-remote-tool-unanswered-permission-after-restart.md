<!--
name: "System Reminder: Remote tool unanswered permission after restart"
description: "Explains why an unanswered remote tool approval wasn't sent again after the session restarted."
ccVersion: "2.1.350"
variables:
  - "RUNS_IN_DONT_ASK_MODE"
  - "TOOL_NAME"
  - "ACTION_LABEL"
-->
${RUNS_IN_DONT_ASK_MODE ? `Permission to use ${TOOL_NAME} has been denied because Claude Code is running in don't ask mode. IMPORTANT: You *may* attempt to accomplish this action using other tools that might naturally be used to accomplish this goal, e.g. using head instead of cat. But you *should not* attempt to work around this denial in malicious ways, e.g. do not use your ability to run tests to execute non-test actions. You should only try to work around this restriction in reasonable ways that do not attempt to bypass the intent behind this denial. If you believe this capability is essential to complete the user's request, STOP and explain to the user what you were trying to do and why you need this permission. Let the user decide how to proceed.` : "This call did not run: it needs the user's answer, and this context cannot show a permission prompt."} This ${ACTION_LABEL} was waiting for the user's answer when the session restarted, and auto mode has no verdict for it. It was not sent again.
