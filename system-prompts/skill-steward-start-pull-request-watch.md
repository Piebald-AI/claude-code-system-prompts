<!--
name: "Skill: Steward start pull request watch"
description: "Sets up a watch with or without an initial review, avoids duplicate reviews, and hands off to the first pass"
ccVersion: "2.1.350"
variables:
  - "STEWARD_COMMAND_NAME"
  - "START_WITH_REVIEW"
  - "PULL_REQUEST_NUMBER"
  - "COMMAND_LEADING_NOTE"
  - "FORMAT_WATCH_STARTUP_TERMS_INSTRUCTIONS"
  - "HAS_AUTO_MERGE_WARNING"
  - "FORMATTED_AUTO_MERGE_WARNING"
  - "TERMS_ALREADY_SHOWN_IN_WATCH_ROW"
  - "USER_ENTERED_WATCH_COMMAND"
  - "QUOTED_FULL_TERMS_LINES"
  - "FORMAT_UNATTENDED_WATCH_RULES"
  - "UNCOMMITTED_WORK_NOTICE_ALREADY_SHOWN"
  - "STATUS_COMMAND"
  - "FORMAT_REVIEW_AGENT_SETUP_GUIDANCE"
  - "PULL_REQUEST_HEAD_SHA"
  - "HOSTED_REVIEW_FOR_HEAD_COMMAND"
  - "CHECK_REVIEWED_COMMIT_IS_ANCESTOR_COMMAND"
  - "LOG_COMMITS_SINCE_REVIEW_COMMAND"
  - "CALL_CODE_REVIEW_INSTRUCTION"
  - "BASE_REMOTE"
  - "BASE_BRANCH"
  - "FORMAT_CHECKOUT_COMMAND_PREFIX"
  - "FETCH_BASE_COMMAND"
  - "FORMAT_PULL_REQUEST_WAKEUP_PROMPT"
  - "FIRST_PASS_DELAY_SECONDS"
  - "FORMAT_PULL_REQUEST_WAIT_AND_STOP_GUIDANCE"
-->
# /${STEWARD_COMMAND_NAME}: ${START_WITH_REVIEW?`review pull request #${PULL_REQUEST_NUMBER}, then watch it`:`watch pull request #${PULL_REQUEST_NUMBER}`}

${COMMAND_LEADING_NOTE}${FORMAT_WATCH_STARTUP_TERMS_INSTRUCTIONS()}${HAS_AUTO_MERGE_WARNING?`

${FORMATTED_AUTO_MERGE_WARNING}`:""}

The full terms of this run, which the user can open ${TERMS_ALREADY_SHOWN_IN_WATCH_ROW?`in that row`:`with ${USER_ENTERED_WATCH_COMMAND} terms`}. They hold as they stand. Print them only if the user asks:

${QUOTED_FULL_TERMS_LINES}

${FORMAT_UNATTENDED_WATCH_RULES()}

## First, what is here

Add a line on any unpushed commits (they go up)${!UNCOMMITTED_WORK_NOTICE_ALREADY_SHOWN?` and uncommitted changes (they don't)`:""}: `${STATUS_COMMAND}`.${UNCOMMITTED_WORK_NOTICE_ALREADY_SHOWN?` Claude Code itself has just told the user that ${USER_ENTERED_WATCH_COMMAND} didn't commit their uncommitted work, so it isn't in the pull request. Don't repeat that.`:""}

${START_WITH_REVIEW?`## 1. Don't do it twice

${FORMAT_REVIEW_AGENT_SETUP_GUIDANCE()} In this order:
- **A hosted review of this head**, if the local \`HEAD\` is ${PULL_REQUEST_HEAD_SHA}: \`${HOSTED_REVIEW_FOR_HEAD_COMMAND}\`. It is running if that prints \`queued\` or \`in_progress\` and it started under an hour ago (\`date -u\`). It is done if that prints \`completed\` and Claude's hosted review has reported on that commit. Either way say so and skip step 2: its findings reach you as a bot's comments.
- **Your own earlier review**, if you have posted one: SHA is the head that it names. If SHA is the local \`HEAD\`, say so and skip step 2. If it is an ancestor of \`HEAD\` (\`${CHECK_REVIEWED_COMMIT_IS_ANCESTOR_COMMAND}\`), look at \`${LOG_COMMITS_SINCE_REVIEW_COMMAND}\`. Nothing but merges of the base: skip step 2. No merge of the base: review only what came since, with \`SHA..HEAD\` as TARGET. Both: keep the whole TARGET.

## 2. Review

${CALL_CODE_REVIEW_INSTRUCTION} Unless step 1 set it, TARGET is \`${BASE_REMOTE}/${BASE_BRANCH}...HEAD\`, after \`${FORMAT_CHECKOUT_COMMAND_PREFIX()}${FETCH_BASE_COMMAND}\`, so that the review covers the local head and its unpushed commits.

If the tool says that the review runs in the background, say so in one line and end your turn, with no wake-up: the findings begin the next turn.

## 3. Hand over to the first pass

This turn changes nothing: no edit, no commit, no push, no comment. Once the findings are back in this turn, or step 1 skipped the review, call`:`## Hand over to the first pass

This turn changes nothing: no edit, no commit, no push, no comment. Call`} ScheduleWakeup with `prompt` exactly `${FORMAT_PULL_REQUEST_WAKEUP_PROMPT()}`, a one-sentence `reason` and `delaySeconds: ${FIRST_PASS_DELAY_SECONDS}`, tell the user that the first check-in starts in a minute, and end the turn. That pass ${START_WITH_REVIEW?`deals with the findings`:`does the work`}. It comes with what has been written on the pull request by then, which code reads afresh for each pass${START_WITH_REVIEW?`: a review can take a while, and somebody may have asked you to stop meanwhile`:""}.

${FORMAT_PULL_REQUEST_WAIT_AND_STOP_GUIDANCE()}
