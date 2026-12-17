<!--
name: "Skill: Steward git-only watch ended"
description: "Reports why a git-only branch watch ended, forbids further changes and suggests restarting only when the branch can still be watched"
ccVersion: "2.1.350"
variables:
  - "STEWARD_COMMAND_NAME"
  - "HEAD_BRANCH"
  - "BRANCH_READ_KIND"
  - "WATCH_END_REPORTED_BY_HOST"
  - "HOST_IS_GITLAB"
  - "HOST_REQUEST_WAS_MERGED"
  - "BRANCH_READ_STATE"
  - "HEAD_REMOTE"
  - "BASE_BRANCH"
  - "PASSES_WITH_NO_REMOTE_LOOK"
  - "WATCH_TIME_IS_UP"
  - "MAX_WATCH_DAYS"
  - "PERMISSION_BYPASS_REASON"
  - "STEWARD_IS_DISABLED"
  - "SESSION_IS_IN_PLAN_MODE"
  - "WATCH_DENIAL_REASON"
  - "WATCH_START_FAILURE_REASON"
  - "WATCH_FENCE_FAILURE_REASON"
  - "BRANCH_READ_FAILURE_REASON"
  - "LAST_BASE_MERGE_UNCHECKED"
  - "UNREAD_WAKEUP_COUNT"
  - "LAST_UNREAD_HOST_ITEM"
  - "LAST_UNREAD_HOST_ITEM_IS_NOT_PATH"
  - "FORMAT_WATCH_RESUME_COMMAND_WITH_READ_FAILURE"
  - "BRANCH_READ_FAILURE_MESSAGE"
  - "EXPECTED_CHECKOUT_PATH"
  - "FORMAT_USER_WATCH_REPORT_INSTRUCTION"
  - "KEEP_WATCHING_COMMAND_APPLIES"
  - "FORMAT_WATCH_RESUME_COMMAND"
  - "RESTART_WITHOUT_OLD_BASE_APPLIES"
  - "FORMATTED_BASELESS_WATCH_ARGUMENTS"
  - "FORMAT_REVIEW_HANDOFF_NOTE"
-->
# /${STEWARD_COMMAND_NAME}: the watch of ${HEAD_BRANCH} has ended

${BRANCH_READ_KIND==="closed"?`${WATCH_END_REPORTED_BY_HOST?`Its ${HOST_IS_GITLAB?`merge request`:`pull request`} was ${HOST_REQUEST_WAS_MERGED?`merged`:`closed without a merge`}.`:`${BRANCH_READ_STATE==="closed"?`${HEAD_BRANCH} is gone from ${HEAD_REMOTE}.`:`${HEAD_BRANCH} adds nothing to ${BASE_BRANCH} any more: it was merged, or its changes got there another way.`}`}`:`${PASSES_WITH_NO_REMOTE_LOOK!==undefined?`For ${PASSES_WITH_NO_REMOTE_LOOK} passes in a row Claude Code's own looks between them couldn't tell whether anything had changed, so each pass cost a turn. Most likely git can't reach the remote: tell the user that \`git ls-remote ${HEAD_REMOTE}\` shows why.`:`${WATCH_TIME_IS_UP?`It has reached its time limit (${MAX_WATCH_DAYS} days at most).`:`${PERMISSION_BYPASS_REASON!==undefined?`Nothing would ask before a command now: ${PERMISSION_BYPASS_REASON}.`:`${STEWARD_IS_DISABLED?`/${STEWARD_COMMAND_NAME} has been turned off.`:`${SESSION_IS_IN_PLAN_MODE?`This session is in plan mode now, where nothing may change. Write no plan in this turn, and call neither ExitPlanMode nor AskUserQuestion.`:`${WATCH_DENIAL_REASON!==undefined?`It can't go on: ${WATCH_DENIAL_REASON}.`:`${WATCH_START_FAILURE_REASON!==undefined?`${WATCH_START_FAILURE_REASON}.`:`${WATCH_FENCE_FAILURE_REASON!==undefined?`Claude Code can no longer hold it to this branch: ${WATCH_FENCE_FAILURE_REASON}.`:`${BRANCH_READ_KIND==="not_yours"?`It can't be looked after from here any more: ${BRANCH_READ_FAILURE_REASON}.`:`${LAST_BASE_MERGE_UNCHECKED?`${UNREAD_WAKEUP_COUNT} wake-ups in a row couldn't check what the last merge of the base changed. That merge may still be open in the checkout: tell the user that \`git status\` shows it.`:`${LAST_UNREAD_HOST_ITEM!==undefined?`${UNREAD_WAKEUP_COUNT} wake-ups in a row couldn't go ahead, and the last one couldn't read ${LAST_UNREAD_HOST_ITEM}.${LAST_UNREAD_HOST_ITEM_IS_NOT_PATH?` So whether anything has changed meanwhile can't be told. Once it can be read again and the user has looked into why, they can run ${FORMAT_WATCH_RESUME_COMMAND_WITH_READ_FAILURE()} to start again.`:""}`:`${BRANCH_READ_KIND==="unknown"?`${UNREAD_WAKEUP_COUNT} wake-ups in a row couldn't read it: ${BRANCH_READ_FAILURE_MESSAGE}.`:`This session's folder is no longer a checkout of ${EXPECTED_CHECKOUT_PATH}.`}`}`}`}`}`}`}`}`}`}`}`}`} The wake-up is cancelled already.

Change nothing: no edit, no commit, no push. Then ${FORMAT_USER_WATCH_REPORT_INSTRUCTION()}: why the watch ended, where the branch stood when you last looked, and what is still open.${KEEP_WATCHING_COMMAND_APPLIES?` End with: "Run ${FORMAT_WATCH_RESUME_COMMAND()} to keep watching."`:`${BRANCH_READ_KIND==="closed"?` There is nothing left to watch, so don't offer to start again.`:`${RESTART_WITHOUT_OLD_BASE_APPLIES?` End with: "Run /${STEWARD_COMMAND_NAME}${FORMATTED_BASELESS_WATCH_ARGUMENTS} to start again." Name no base in that line, whatever an earlier pass said.`:""}`}`}${FORMAT_REVIEW_HANDOFF_NOTE()}
