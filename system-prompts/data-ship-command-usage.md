<!--
name: "Data: Ship command usage"
description: "Explains /ship syntax and how its review and watch differ between GitHub and other Git hosts"
ccVersion: "2.1.333"
variables:
  - "INVOKED_SHIP_COMMAND"
  - "WATCH_LIMIT_DAYS"
  - "STEWARD_COMMAND_NAME"
  - "ALTERNATE_SHIP_COMMAND_NAME"
-->
Usage: ${INVOKED_SHIP_COMMAND} [low|medium|high|xhigh|max] [pull request number or URL] [+bot ...]
On GitHub, with no pull request yet, commits and pushes your work and opens one (public repository: commit first). Reviews your change in this session, then watches the pull request for up to ${WATCH_LIMIT_DAYS} days.
+bot also reads that bot's comments. /ship stop ends the watch. ${INVOKED_SHIP_COMMAND} terms shows the full terms.
On another host, it reviews the branch that is checked out. If that branch is pushed, it watches it too. If not, Claude may offer to commit and push it, and then /${STEWARD_COMMAND_NAME} starts the watch. ${INVOKED_SHIP_COMMAND==="/ship"?INVOKED_SHIP_COMMAND:`/${ALTERNATE_SHIP_COMMAND_NAME}`} origin/main names the base branch.
