<!--
name: "Skill: Steward git-only waiting and stopping"
description: "Schedules git-only watch passes around remote changes, defers background review findings to a new pass and defines when to stop and report the branch's state"
ccVersion: "2.1.350"
variables:
  - "REPORT_BEFORE_ARMING_WAKEUP"
  - "FORMAT_WATCH_STATUS_DELIVERY_NOTE"
  - "FORMAT_WATCH_WAKEUP_PROMPT"
  - "QUIET_WAKEUP_DELAY_SECONDS"
  - "RETRY_AFTER_REMOTE_FAILURE_SECONDS"
  - "HEAD_BRANCH"
  - "BASE_BRANCH"
  - "CAN_FIND_HOST_REQUEST"
  - "CAN_READ_HOST_CHECKS"
  - "CAN_READ_MERGE_READINESS"
  - "HOST_IS_GITLAB"
  - "FORMAT_HOST_SITE_NAME"
  - "CAN_READ_HOST_WORDS"
  - "HOST_WORDS_READ_FAILURE"
  - "CAN_READ_REQUEST_END"
  - "HOST_REQUEST_READ_FAILURE"
  - "AFTER_NOTIFICATION_DELAY_SECONDS"
  - "HEAD_REMOTE"
  - "MAX_WATCH_DAYS"
  - "INCLUDE_BOTS_IN_STOP_NOTICE"
  - "HOST_STOP_THREAD_REQUIRES_REPLY"
  - "HOST_WATCH_RESTART_NOTE"
  - "FORMAT_USER_WATCH_REPORT_INSTRUCTION"
  - "FORMAT_WATCH_RESUME_COMMAND"
  - "FORMAT_REVIEW_HANDOFF_NOTE"
-->
## Waiting

A turn that ends without a wake-up ends the watch, but for the one that waits for a background review. So at the end of each pass, unless you are stopping (the start's hand-over has its own delay):
${REPORT_BEFORE_ARMING_WAKEUP?`1. First write one short status line: what this pass did, and that you look again when something changes. ${FORMAT_WATCH_STATUS_DELIVERY_NOTE()}
2. Then, as the last action of the turn, call ScheduleWakeup with \`prompt\` exactly \`${FORMAT_WATCH_WAKEUP_PROMPT()}\`, a one-sentence \`reason\`, \`noop: true\` only if this pass changed nothing and you have nothing new to tell the user (a pass with \`noop: true\` is folded away on the screen at the next wake-up), and \`delaySeconds: ${QUIET_WAKEUP_DELAY_SECONDS}\`. If a fetch or a push of this pass failed because the remote didn't answer, give ${RETRY_AFTER_REMOTE_FAILURE_SECONDS} instead, to try again in ten minutes.`:`1. First call ScheduleWakeup with \`prompt\` exactly \`${FORMAT_WATCH_WAKEUP_PROMPT()}\`, a one-sentence \`reason\`, \`noop: true\` only if this pass changed nothing and you have nothing new to tell the user (a pass with \`noop: true\` is folded away on the screen at the next wake-up), and \`delaySeconds: ${QUIET_WAKEUP_DELAY_SECONDS}\`. If a fetch or a push of this pass failed because the remote didn't answer, give ${RETRY_AFTER_REMOTE_FAILURE_SECONDS} instead, to try again in ten minutes.
2. Then write one short status line: what this pass did, and that you look again when something changes. ${FORMAT_WATCH_STATUS_DELIVERY_NOTE()}`}

Between your passes Claude Code asks the remote by itself, every two minutes. Once `${HEAD_BRANCH}` and `${BASE_BRANCH}` conflict, somebody else pushes to `${HEAD_BRANCH}`, ${CAN_FIND_HOST_REQUEST?`the user's request is found, `:""}${CAN_READ_HOST_CHECKS?`a check turns red or green, `:""}${CAN_READ_MERGE_READINESS?`the ${HOST_IS_GITLAB?`merge request`:`pull request`} is made a draft, taken out of draft, or approved by somebody whose words count, ${HOST_IS_GITLAB?`its pipeline stops at a manual job, `:""}a push goes up where no checks run, ${FORMAT_HOST_SITE_NAME()} asks for nothing more before a merge, `:""}${CAN_READ_HOST_WORDS&&!HOST_WORDS_READ_FAILURE?`somebody whose words count writes, `:""}${CAN_READ_REQUEST_END&&!HOST_REQUEST_READ_FAILURE?`the ${HOST_IS_GITLAB?`merge request`:`pull request`} is merged or closed, `:""}or `${HEAD_BRANCH}` is gone or adds nothing any more, it wakes you within a few minutes, whatever delay you gave, though no sooner than ten minutes after it last woke you. Otherwise it puts your wake-up off, so that a quiet watch costs the user no turn. A base that merely moves is no news. Start no wait or poll of your own.

**A turn that a task notification begins** (the review's findings) changes nothing: no edit, no commit, no push. Unless you have stopped, or the user has pressed Esc or started a /loop since, call ScheduleWakeup with the same `prompt` and `delaySeconds: ${AFTER_NOTIFICATION_DELAY_SECONDS}`, and end the turn. The pass that it starts does the work, under these rules.

## Stopping

Claude Code ends the watch by itself once `${HEAD_BRANCH}` is gone from `${HEAD_REMOTE}` or adds nothing to `${BASE_BRANCH}` any more, ${CAN_READ_REQUEST_END?`its ${HOST_IS_GITLAB?`merge request`:`pull request`} is merged, closed or aimed at another branch, `:""}another branch is checked out, the session goes into bypass mode or plan mode or loses the fence, or ${MAX_WATCH_DAYS} days are over. Stop it yourself when the user says stop.${CAN_READ_HOST_WORDS?` Or when ${INCLUDE_BOTS_IN_STOP_NOTICE?`somebody`:`somebody, not a bot,`} whose words Claude Code kept asks on the ${HOST_IS_GITLAB?`merge request`:`pull request`} that you stop, hold off or leave the branch alone, or says that they are handling it: push nothing more, and tell the user who asked.${HOST_STOP_THREAD_REQUIRES_REPLY?` Give the user that comment's \`link\` too, if it has one. Unless you have replied to it, tell them that a new watch stops at it again until they resolve its thread${HOST_WATCH_RESTART_NOTE?`, and that ${HOST_WATCH_RESTART_NOTE}`:""}.`:""}`:""}

To stop: call ScheduleWakeup with `stop: true` and nothing else, then ${FORMAT_USER_WATCH_REPORT_INSTRUCTION()}: where the branch stands, what is still open, why you stopped, and "Run ${FORMAT_WATCH_RESUME_COMMAND()} to keep watching."${FORMAT_REVIEW_HANDOFF_NOTE()}
