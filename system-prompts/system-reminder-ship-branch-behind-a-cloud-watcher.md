<!--
name: "System Reminder: Ship branch behind a cloud watcher"
description: "Explains why Ship skipped review when the branch is behind an active cloud watcher and what the user can do next"
ccVersion: "2.1.350"
variables:
  - "IS_PR_STEWARD_WATCHED"
  - "PULL_REQUEST_NUMBER"
-->
The claude-ship-watching${IS_PR_STEWARD_WATCHED ? ` and claude-pr-steward-watching labels on #${PULL_REQUEST_NUMBER} say a cloud session or PR Steward` : ` label on #${PULL_REQUEST_NUMBER} says a cloud session`} is already watching it. It also pushes to the branch. Your local branch doesn't match GitHub. To add work from here, ${IS_PR_STEWARD_WATCHED ? "wait until the claude-pr-steward-is-working label is gone, " : ""}pull, then commit and push. /ship started no review. For one, run /ship again once your branch matches GitHub and nothing is left to commit.
${IS_PR_STEWARD_WATCHED ? "To stop it, archive the session at https://claude.ai/code if it hasn't ended, and remove both labels, which also stops PR Steward." : "To stop that session, archive it at https://claude.ai/code and remove the label."}
