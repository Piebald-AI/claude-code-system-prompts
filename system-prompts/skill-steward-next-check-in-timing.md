<!--
name: "Skill: Steward next check-in timing"
description: "Schedules the next watch pass sooner after a push or during active checks and allows quiet passes to be hidden"
ccVersion: "2.1.350"
variables:
  - "REPORT_BEFORE_ARMING_WAKEUP"
  - "IMMEDIATE_WATCH_STATUS_DELIVERY_NOTE"
  - "STEWARD_COMMAND_NAME"
  - "PULL_REQUEST_NUMBER"
  - "AFTER_PUSH_DELAY_SECONDS"
  - "CHECKS_RUNNING_DELAY_SECONDS"
  - "IDLE_DELAY_SECONDS"
-->
${REPORT_BEFORE_ARMING_WAKEUP?`1. First write one short status line: what this pass did, what the pull request waits for, and that you look again when something changes. ${IMMEDIATE_WATCH_STATUS_DELIVERY_NOTE}
2. Then, as the last action of the turn, call ScheduleWakeup with \`prompt\` exactly \`/${STEWARD_COMMAND_NAME} --tend ${PULL_REQUEST_NUMBER}\`, a one-sentence \`reason\`, \`noop: true\` only if this pass changed nothing and you have nothing new to tell the user (a pass with \`noop: true\` is folded away on the screen at the next wake-up, so a first Ready or Still needed report, or a question, is never one), and \`delaySeconds\`:
   - ${AFTER_PUSH_DELAY_SECONDS} if you pushed in this pass, or left a red check's log to a later pass and no check is pending, or \`mergeable\` is \`UNKNOWN\`, or gh says "no checks reported" within five minutes of a push: checks take a moment to show up. Any later, this repository runs no checks on that head, which counts as green and as nothing running.
   - ${CHECKS_RUNNING_DELAY_SECONDS} while checks run (bucket \`pending\`). A check that has been pending for over an hour counts as not running.
   - ${IDLE_DELAY_SECONDS} when nothing is running.`:`1. First call ScheduleWakeup with \`prompt\` exactly \`/${STEWARD_COMMAND_NAME} --tend ${PULL_REQUEST_NUMBER}\`, a one-sentence \`reason\`, \`noop: true\` only if this pass changed nothing and you have nothing new to tell the user (a pass with \`noop: true\` is folded away on the screen at the next wake-up, so a first Ready or Still needed report, or a question, is never one), and \`delaySeconds\`:
   - ${AFTER_PUSH_DELAY_SECONDS} if you pushed in this pass, or left a red check's log to a later pass and no check is pending, or \`mergeable\` is \`UNKNOWN\`, or gh says "no checks reported" within five minutes of a push: checks take a moment to show up. Any later, this repository runs no checks on that head, which counts as green and as nothing running.
   - ${CHECKS_RUNNING_DELAY_SECONDS} while checks run (bucket \`pending\`). A check that has been pending for over an hour counts as not running.
   - ${IDLE_DELAY_SECONDS} when nothing is running.
2. Then write one short status line: what this pass did, what the pull request waits for, and that you look again when something changes. ${IMMEDIATE_WATCH_STATUS_DELIVERY_NOTE}`}
