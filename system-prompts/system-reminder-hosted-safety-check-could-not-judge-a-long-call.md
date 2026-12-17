<!--
name: "System Reminder: Hosted safety check could not judge a long call"
description: "Tells Claude to split a long call if needed and report the action that did not run."
ccVersion: "2.1.350"
variables:
  - "NO_VERDICT_REASON"
-->
${NO_VERDICT_REASON} That is not a judgment that the action is unsafe. If you have other tasks that don't depend on this action, continue working on those. Don't issue the same call again. The call or the conversation is too long for the check. If the call itself is long and you still need it, split it into smaller calls. When you finish, say in your reply or report what didn't run and why, so that a person can decide whether to ask for it.
