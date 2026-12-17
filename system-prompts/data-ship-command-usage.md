<!--
name: "Data: Ship command usage"
description: "Explains /ship syntax and how its review and watch differ between GitHub and other Git hosts"
ccVersion: "2.1.350"
variables:
  - "INVOKED_SHIP_COMMAND"
  - "WATCH_LIMIT_DAYS"
  - "HOST_KIND"
  - "STEWARD_COMMAND_NAME"
  - "HOST_DISPLAY_NAME"
  - "CAN_PROMPT_FOR_HOST_API_TOKEN"
  - "ALTERNATE_SHIP_COMMAND_NAME"
-->
Usage: ${INVOKED_SHIP_COMMAND} [low|medium|high|xhigh|max] [pull request number or URL] [+bot ...]
On GitHub, with no pull request yet, commits and pushes your work and opens one (public repository: commit first). Reviews your change in this session, then watches the pull request for up to ${WATCH_LIMIT_DAYS} days.
+bot also reads that bot's comments. /ship stop ends the watch. ${INVOKED_SHIP_COMMAND} terms shows the full terms.
${HOST_KIND===undefined?`On another host, it reviews the branch that is checked out. If that branch is pushed, it watches it too. If not, Claude may offer to commit and push it, and then /${STEWARD_COMMAND_NAME} starts the watch.`:`On another code host, it reviews the branch and watches it. On ${HOST_DISPLAY_NAME} it first commits any uncommitted work (public project: commit first), pushes, and opens the ${HOST_KIND==="gitlab"?"merge request":"pull request"}, with the sign-in that git keeps (in VS Code and the desktop app, only after you pick Allow). If git has no saved sign-in that the host's web API accepts, ${CAN_PROMPT_FOR_HOST_API_TOKEN?"it uses a token that you paste when it asks in a terminal. With neither, ":""}it commits and pushes nothing, and shows how to save one. Where it leaves the push alone, as on any other host, Claude may offer it after the review, and then /${STEWARD_COMMAND_NAME} starts the watch.`} ${INVOKED_SHIP_COMMAND==="/ship"?INVOKED_SHIP_COMMAND:`/${ALTERNATE_SHIP_COMMAND_NAME}`} origin/main names the base branch.
