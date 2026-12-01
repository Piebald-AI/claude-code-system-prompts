<!--
name: "Data: Ship interrupted commit and push status"
description: "Reports where an interrupted /ship stopped and explains what may already have reached GitHub"
ccVersion: "2.1.333"
variables:
  - "STOP_REASON_TEXT"
  - "PUBLIC_REPOSITORY_REFUSAL_TEXT"
  - "PULL_REQUEST_NUMBER"
  - "SHIP_COMMAND_NAME"
  - "ANSWER_WINDOW_REFUSAL_TEXT"
  - "LATE_ANSWER_REFUSAL_TEXT"
  - "EARLY_ALLOW_REFUSAL_TEXT"
  - "AUTO_MERGE_REFUSAL_TEXT"
  - "TERMINAL_REASON_NOTE"
  - "BRANCH_NAME"
  - "STOP_RESULT"
  - "IS_SHOWN_LATE_FIELD"
  - "SHIP_STAGE_NUMBER"
  - "INCLUDE_END_OF_RUN_NOTE"
-->
${[STOP_REASON_TEXT===PUBLIC_REPOSITORY_REFUSAL_TEXT?`${STOP_REASON_TEXT} ${PULL_REQUEST_NUMBER===void 0?"Open the pull request":"Push to your pull request"} yourself, then run ${SHIP_COMMAND_NAME} again.`:STOP_REASON_TEXT?`${STOP_REASON_TEXT} No changes were made. ${STOP_REASON_TEXT===ANSWER_WINDOW_REFUSAL_TEXT?`Run ${SHIP_COMMAND_NAME} again, and answer there. If you did answer there, turn remote control off first (run /rc).`:STOP_REASON_TEXT===LATE_ANSWER_REFUSAL_TEXT||STOP_REASON_TEXT===EARLY_ALLOW_REFUSAL_TEXT?`Run ${SHIP_COMMAND_NAME} again.`:`${STOP_REASON_TEXT===AUTO_MERGE_REFUSAL_TEXT?"Once auto-merge is off, a":"A"} new ${SHIP_COMMAND_NAME} asks again.`}`:`${SHIP_COMMAND_NAME} didn't commit or push anything. ${TERMINAL_REASON_NOTE}`,`${STOP_REASON_TEXT?`${STOP_REASON_TEXT} It pushed nothing.`:`${SHIP_COMMAND_NAME} couldn't finish the commit, and pushed nothing.`} ${PULL_REQUEST_NUMBER===void 0?"The checkout may be on a new branch now, with work":"Work may be"} staged or committed${PULL_REQUEST_NUMBER===void 0?": git status shows":" now: git status and git log show"} it.${STOP_REASON_TEXT?"":` ${TERMINAL_REASON_NOTE}`}`,`Your work is committed on ${BRANCH_NAME}, in this checkout only. ${STOP_REASON_TEXT??`${SHIP_COMMAND_NAME} pushed nothing. ${TERMINAL_REASON_NOTE}`} On that branch, git reset HEAD~1 would take the commit back and keep the files.`,STOP_RESULT?.IS_SHOWN_LATE_FIELD?`${SHIP_COMMAND_NAME} pushed your commits, but GitHub doesn't show them on ${PULL_REQUEST_NUMBER===void 0?"the pull request":`pull request #${PULL_REQUEST_NUMBER}`} yet. Run ${SHIP_COMMAND_NAME} again in a moment.`:`${STOP_REASON_TEXT??`${SHIP_COMMAND_NAME} couldn't finish. ${TERMINAL_REASON_NOTE}`} ${PULL_REQUEST_NUMBER===void 0?`${BRANCH_NAME} may or may not be on GitHub by now, and a pull request may be open: the repository's page there shows both.`:`Your newest commits may or may not be in pull request #${PULL_REQUEST_NUMBER} by now: its page shows that.`}`][SHIP_STAGE_NUMBER-1]}${INCLUDE_END_OF_RUN_NOTE?` ${SHIP_COMMAND_NAME} is over: nothing is left to do for it.`:""}
