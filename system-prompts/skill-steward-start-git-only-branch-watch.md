<!--
name: "Skill: Steward start git-only branch watch"
description: "Starts a git-only branch watch with its terms and command rules, optionally runs a review and schedules the first pass without changing files in the startup turn"
ccVersion: "2.1.350"
variables:
  - "STEWARD_COMMAND_NAME"
  - "START_WITH_REVIEW"
  - "HEAD_BRANCH"
  - "COMMAND_LEADING_NOTE"
  - "TERMS_ALREADY_SHOWN"
  - "QUOTED_START_LINES"
  - "SHOW_HOST_COMMANDS_NOTICE"
  - "QUOTED_FULL_TERMS_LINES"
  - "HAS_REMOVED_PREVIOUSLY_PUSHED_COMMITS"
  - "FORMATTED_REMOVED_COMMIT_LIST"
  - "HEAD_TIP_OR_REMOTE_REF"
  - "UNCOMMITTED_WORK_NOTICE_ALREADY_SHOWN"
  - "USER_ENTERED_COMMAND"
  - "HEAD_REMOTE"
  - "STATUS_COMMAND"
  - "FORMAT_GIT_ONLY_WATCH_RULES"
  - "FORMAT_HOST_AUTO_MERGE_GUIDANCE"
  - "SHOW_AZURE_PUSH_AUTH_GUIDANCE"
  - "HAS_EXPLICIT_AZURE_WATCH_BASE"
  - "AZURE_BASE_REMOTE"
  - "AZURE_BASE_BRANCH"
  - "AZURE_STEWARD_BOT_ARGUMENTS"
  - "SHOW_PUSH_NOTIFICATION_GUIDANCE"
  - "SANDBOX_ENABLED"
  - "FORMAT_CHECKOUT_COMMAND_PREFIX"
  - "FETCH_BASE_COMMAND"
  - "FORMAT_SANDBOX_HOST_NOTE"
  - "REMOTE_HOST_NAME"
  - "HAS_REVIEW_OF_CURRENT_HEAD"
  - "LATEST_REVIEWED_HEAD"
  - "FORMAT_ALREADY_REVIEWED_HEAD_INSTRUCTIONS"
  - "REVIEW_STEP_NUMBER"
  - "CALL_CODE_REVIEW_INSTRUCTION"
  - "FORMATTED_BASE_REF"
  - "HANDOVER_STEP_NUMBER"
  - "FORMAT_WATCH_WAKEUP_PROMPT"
  - "HAS_WORK_NOW"
  - "AFTER_NOTIFICATION_DELAY_SECONDS"
  - "QUIET_WAKEUP_DELAY_SECONDS"
  - "FORMAT_GIT_ONLY_WAIT_AND_STOP_GUIDANCE"
-->
# /${STEWARD_COMMAND_NAME}: ${START_WITH_REVIEW?`review ${HEAD_BRANCH}, then watch it`:`watch ${HEAD_BRANCH}`}, with git alone

${COMMAND_LEADING_NOTE}${TERMS_ALREADY_SHOWN?`Claude Code itself has already shown the user these lines. Don't repeat them:`:`Before any tool call, begin your reply with these lines, word for word, as plain text, without the ">":`}

${QUOTED_START_LINES}
${!TERMS_ALREADY_SHOWN&&SHOW_HOST_COMMANDS_NOTICE?`
The commands in those lines are the user's to run, not yours. Never ask the user for a token or a password. If they paste one here, tell them to revoke it.
`:""}
The full terms of this run${TERMS_ALREADY_SHOWN?`, which the user can open in that row`:""}. They hold as they stand. Print them only if the user asks:

${QUOTED_FULL_TERMS_LINES}

Add a line on any unpushed commits (they go up${HAS_REMOVED_PREVIOUSLY_PUSHED_COMMITS?`, but not ${FORMATTED_REMOVED_COMMIT_LIST}, pushed earlier and then removed from the branch: say so, push nothing, and ask what they want`:""}), which `git log --oneline ${HEAD_TIP_OR_REMOTE_REF}..HEAD` lists${UNCOMMITTED_WORK_NOTICE_ALREADY_SHOWN?`. Claude Code itself has just told the user that ${USER_ENTERED_COMMAND} didn't commit their uncommitted work, so it isn't on ${HEAD_BRANCH} at ${HEAD_REMOTE}. Don't repeat that.`:`, and on uncommitted changes (they don't), which \`${STATUS_COMMAND}\` shows.`}

${FORMAT_GIT_ONLY_WATCH_RULES()}${FORMAT_HOST_AUTO_MERGE_GUIDANCE()}${SHOW_AZURE_PUSH_AUTH_GUIDANCE ? `

If your push gets "Authentication failed", git's sign-in has expired or can only read. Don't push again. Tell the user once to type \`/steward${HAS_EXPLICIT_AZURE_WATCH_BASE ? ` ${AZURE_BASE_REMOTE}/${AZURE_BASE_BRANCH}` : ""}${AZURE_STEWARD_BOT_ARGUMENTS}\`, which gives the steps to replace it.${SHOW_PUSH_NOTIFICATION_GUIDANCE ? " Send that in one line through PushNotification too: the user may be away." : ""} Never ask the user for a token or a password. If they paste one here, tell them to revoke it.` : ""}

${SANDBOX_ENABLED?`## First, try the remote

Run \`${FORMAT_CHECKOUT_COMMAND_PREFIX()}${FETCH_BASE_COMMAND}\`${FORMAT_SANDBOX_HOST_NOTE()} now, while the user is here. If the sandbox blocks it (the message speaks of a network or host allowlist), this watch can't work: try no other way, stop as "Stopping" says, and tell the user that Claude Code's sandbox doesn't let git reach ${REMOTE_HOST_NAME}, in the message's own terms.

`:""}${HAS_REVIEW_OF_CURRENT_HEAD?`## 1. Don't do it twice

Your newest review comment on it names the head ${LATEST_REVIEWED_HEAD}. ${START_WITH_REVIEW?`SHA is that head. ${FORMAT_ALREADY_REVIEWED_HEAD_INSTRUCTIONS()}`:`That is the local \`HEAD\`: say so, and don't review it again.`}

`:""}${START_WITH_REVIEW?`## ${REVIEW_STEP_NUMBER}. Review

${CALL_CODE_REVIEW_INSTRUCTION} ${HAS_REVIEW_OF_CURRENT_HEAD?`Unless step 1 set it, `:""}TARGET is \`${FORMATTED_BASE_REF}...HEAD\`, after \`${FORMAT_CHECKOUT_COMMAND_PREFIX()}${FETCH_BASE_COMMAND}\`${FORMAT_SANDBOX_HOST_NOTE()}, so that the review covers the local head and its unpushed commits.

If the tool says that the review runs in the background, say so in one line and end your turn, with no wake-up: the findings begin the next turn.

## ${HANDOVER_STEP_NUMBER}. Hand over to the first pass

This turn changes nothing: no edit, no commit, no push. Once the findings are back in this turn, ${HAS_REVIEW_OF_CURRENT_HEAD?`or step 1 skipped the review, `:""}call`:`## ${HAS_REVIEW_OF_CURRENT_HEAD?`2. `:""}Hand over to the first pass

This turn changes nothing: no edit, no commit, no push. Call`} ScheduleWakeup with `prompt` exactly `${FORMAT_WATCH_WAKEUP_PROMPT()}`, a one-sentence `reason` and ${HAS_WORK_NOW?`\`delaySeconds: ${AFTER_NOTIFICATION_DELAY_SECONDS}\`, tell the user that the first check-in starts in a minute, and end the turn. That pass ${START_WITH_REVIEW?`deals with the findings`:`does the work`}.`:`\`delaySeconds: ${QUIET_WAKEUP_DELAY_SECONDS}\`, tell the user that nothing needs doing now and that you look again when something changes, and end the turn.`}

${FORMAT_GIT_ONLY_WAIT_AND_STOP_GUIDANCE()}
