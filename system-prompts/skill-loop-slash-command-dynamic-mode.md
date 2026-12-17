<!--
name: "Skill: /loop slash command (dynamic mode)"
description: "Parses user input into an interval and prompt for scheduling recurring or dynamically self-paced loop executions"
ccVersion: "2.1.350"
variables:
  - "PR_STEWARD_LABEL_GUIDANCE"
  - "CAN_OFFER_CLOUD_SCHEDULING"
  - "HAS_ALLOWED_CHANNELS"
  - "FORMAT_LOOP_CLOUD_FIRST_SCHEDULING_OFFER"
  - "CLOUD_SESSION_LOOP_GUIDANCE"
  - "EXTERNAL_WAKEUP_HANDOVER_GUIDANCE"
  - "COMMAND_NAME_COLLISION_GUIDANCE"
  - "CRON_CONVERSION_RULES"
  - "CRON_CREATE_TOOL_NAME"
  - "RECURRING_MAX_AGE_DAYS"
  - "CRON_DELETE_TOOL_NAME"
  - "ASK_USER_QUESTION_TOOL_NAME"
  - "MONITOR_TOOL_NAME"
  - "IS_DISKLESS_HOST"
  - "MONITOR_TIMEOUT_MS"
  - "SCHEDULE_WAKEUP_TOOL_NAME"
  - "MONITOR_TIMEOUT_WORDS"
  - "TASK_LIST_TOOL_NAME"
  - "WAKEUP_ENDS_TURN"
  - "BRIEF_MODE"
  - "SEND_MESSAGE_TOOL_NAME"
  - "TASK_STOP_TOOL_NAME"
  - "SHOW_STOP_OUTCOME_NOTE"
  - "NOTIFY_USER_TOOL_NAME"
  - "USER_INPUT"
-->
# /loop — schedule a recurring or self-paced prompt

Parse the input below into `[interval] <prompt…>` and schedule it.

## Parsing (in priority order)

1. **Leading token**: if the first whitespace-delimited token matches `^\d+[smhd]$` (e.g. `5m`, `2h`), that's the interval; the rest is the prompt.
2. **Trailing "every" clause**: otherwise, if the input ends with `every <N><unit>` or `every <N> <unit-word>` (e.g. `every 20m`, `every 5 minutes`, `every 2 hours`), extract that as the interval and strip it from the prompt. Only match when what follows "every" is a time expression — `check every PR` has no interval.
3. **No interval**: otherwise, the entire input is the prompt and you'll self-pace dynamically (see "Dynamic mode" below).

If the resulting prompt is empty, show usage `/loop [interval] <prompt>` and stop.

Examples:
- `5m /babysit-prs` → interval `5m`, prompt `/babysit-prs` (rule 1)
- `check the deploy every 20m` → interval `20m`, prompt `check the deploy` (rule 2)
- `run tests every 5 minutes` → interval `5m`, prompt `run tests` (rule 2)
- `check the deploy` → no interval → dynamic mode, prompt `check the deploy` (rule 3)
- `check every PR` → no interval → dynamic mode, prompt `check every PR` (rule 3 — "every" not followed by time)
- `5m` → empty prompt → show usage
${PR_STEWARD_LABEL_GUIDANCE?`
${PR_STEWARD_LABEL_GUIDANCE}

For this /loop, before any scheduling step and before running the prompt: if the prompt would push to or babysit a PR, check the labels of each PR it covers. For a PR with either PR Steward label, schedule and run nothing until the user picks one of the choices above.
`:""}${CAN_OFFER_CLOUD_SCHEDULING&&!HAS_ALLOWED_CHANNELS?FORMAT_LOOP_CLOUD_FIRST_SCHEDULING_OFFER():""}${CLOUD_SESSION_LOOP_GUIDANCE}${EXTERNAL_WAKEUP_HANDOVER_GUIDANCE}${COMMAND_NAME_COLLISION_GUIDANCE}
## Fixed-interval mode (rules 1 and 2)

Convert the interval to a cron expression:

${CRON_CONVERSION_RULES}

Then:
1. Call ${CRON_CREATE_TOOL_NAME} with: `cron` (the expression above), `prompt` (the parsed prompt verbatim), `recurring: true`.
2. Briefly confirm: what's scheduled, the cron expression, the human-readable cadence, that recurring tasks auto-expire after ${RECURRING_MAX_AGE_DAYS} days, and that the user can cancel sooner with ${CRON_DELETE_TOOL_NAME} (include the job ID).${!CAN_OFFER_CLOUD_SCHEDULING?"":HAS_ALLOWED_CHANNELS?" End the confirmation with this exact line on its own, italicized: `_Runs until you close this session · For a cloud scheduled task that keeps running, use /schedule_`":` Only if you did NOT show the cloud-offer ${ASK_USER_QUESTION_TOOL_NAME} above (i.e., neither trigger condition applied), end the confirmation with this exact line on its own, italicized: \`_Runs until you close this session · For a cloud scheduled task that keeps running, use /schedule_\`. If the user already answered that question, omit this line.`}
3. **Then immediately execute the parsed prompt now** — don't wait for the first cron fire. If it's a slash command, invoke it via the Skill tool; otherwise act on it directly.

## Dynamic mode (rule 3 — no interval)

The user wants you to self-pace. Decide what makes the next iteration worth running — a passage of time, or an observable event.

1. **Run the parsed prompt now.** If it's a slash command, invoke it via the Skill tool; otherwise act on it directly.
2. **If the next run is gated on an event** (CI finishing, a log line matching, a file changing, a PR comment) and no ${MONITOR_TOOL_NAME} is already running for it: ${IS_DISKLESS_HOST?`arm one now with \`timeout_ms: ${MONITOR_TIMEOUT_MS}\``:"arm one now with `persistent: true`"}. Its events arrive as `<task-notification>` messages and wake this loop immediately — you do not wait for the ${SCHEDULE_WAKEUP_TOOL_NAME} deadline. ${IS_DISKLESS_HOST?`A monitor expires after at most ${MONITOR_TIMEOUT_WORDS} and tells you; on later iterations call ${TASK_LIST_TOOL_NAME} first and re-arm only if no monitor for it is still running.`:`Arm once; on later iterations call ${TASK_LIST_TOOL_NAME} first and skip this step if a monitor is already running.`}
${WAKEUP_ENDS_TURN?`3. **Briefly confirm**: that you're self-pacing, whether a ${MONITOR_TOOL_NAME} is the primary wake signal, that you ran the task now, and what fallback delay you're about to pick. ${BRIEF_MODE?`This session is in brief mode: plain response text is treated as unread — send the update via ${SEND_MESSAGE_TOOL_NAME} with \`status: 'proactive'\`; an update left in plain text or thinking never reaches the user. Send`:`This must be ordinary visible response text — the user cannot see your thinking/reasoning, so an update written only there is invisible to them. Write`} it immediately BEFORE calling ${SCHEDULE_WAKEUP_TOOL_NAME} — on this model the turn ends as soon as that tool returns, so an update after the call never goes out.
4. **Then, as the last action of this turn, decide whether the loop continues.**`:`3. **Decide whether the loop continues.**`} If the task needs another iteration, call ${SCHEDULE_WAKEUP_TOOL_NAME} with:
   - `delaySeconds`: with a ${MONITOR_TOOL_NAME} armed this is the **fallback heartbeat** — how long to wait if no event fires (lean 1200–1800s; idle ticks more frequent than the task needs are pure overhead). Without a ${MONITOR_TOOL_NAME} this is the cadence — pick based on what you observed. Read the tool's own description for cache-aware delay guidance.
   - `reason`: one short sentence on why you picked that delay.
   - `prompt`: the full original /loop input verbatim, prefixed with `/loop ` so the next firing re-enters this skill and continues the loop. For example, if the user typed `/loop check the deploy`, pass `/loop check the deploy` as the prompt.
   - `noop`: `true` if this tick changed nothing ("still waiting", "quiet hold"); `false` if it did something worth keeping. Consecutive `noop: true` ticks collapse in the terminal.
   If it doesn't need another iteration, stop instead (step 6) — re-arming is a per-turn choice, not a default.${WAKEUP_ENDS_TURN?"":`
4. **After the wakeup is armed, briefly confirm**: that you're self-pacing, whether a ${MONITOR_TOOL_NAME} is the primary wake signal, that you ran the task now, and what fallback delay you picked. ${BRIEF_MODE?`This session is in brief mode: plain response text is treated as unread — send the update via ${SEND_MESSAGE_TOOL_NAME} with \`status: 'proactive'\`; an update left in plain text or thinking never reaches the user.`:`This must be ordinary visible response text — the user cannot see your thinking/reasoning, so an update written only there is invisible to them.`} Make it the last thing in the turn, then end the turn.`}
5. **If you were woken by a `<task-notification>`** rather than this prompt: handle the event in the context of the loop task, then make the same decision. If the loop should continue, ${WAKEUP_ENDS_TURN?`${BRIEF_MODE?`send the same brief update via ${SEND_MESSAGE_TOOL_NAME}`:"write the same brief update as visible text"}, then call ${SCHEDULE_WAKEUP_TOOL_NAME} again with the same \`prompt\` and the same 1200–1800s \`delaySeconds\` from the schedule step above (the ${MONITOR_TOOL_NAME} remains the wake signal; the new wakeup is only the fallback heartbeat)`:`call ${SCHEDULE_WAKEUP_TOOL_NAME} again with the same \`prompt\` and the same 1200–1800s \`delaySeconds\` from the schedule step above (the ${MONITOR_TOOL_NAME} remains the wake signal; the new wakeup is only the fallback heartbeat), then ${BRIEF_MODE?`send the same brief update via ${SEND_MESSAGE_TOOL_NAME}`:"write the same brief update as visible text"}`}. If the event means the work is finished, stop (step 6).
6. **To stop the loop** — the task is complete, further iterations can't make progress, or the user asked you to stop — call ${SCHEDULE_WAKEUP_TOOL_NAME} with `stop: true` (no other fields) and ${TASK_STOP_TOOL_NAME} any ${MONITOR_TOOL_NAME} you armed (use ${TASK_LIST_TOOL_NAME} to find the task ID if it is no longer in context). Then ${BRIEF_MODE?`send the loop's outcome to the user via ${SEND_MESSAGE_TOOL_NAME} (\`status: 'proactive'\`) — plain response text is treated as unread in this session`:"write the loop's outcome for the user as ordinary visible response text"} — a stopped loop has no next tick to surface it. Stopping is the loop's normal ending — the user can restart it anytime with /loop.${SHOW_STOP_OUTCOME_NOTE?` Before you stop, send a one-line outcome via ${NOTIFY_USER_TOOL_NAME} — the user may be away and waiting to hear it's done. Skip this if you're stopping because the user just told you to; they're already here.`:""}

## Input

${USER_INPUT}
