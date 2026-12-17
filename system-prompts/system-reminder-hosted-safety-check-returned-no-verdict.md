<!--
name: "System Reminder: Hosted safety check returned no verdict"
description: "Tells Claude to leave the blocked action alone unless a person asks for it again."
ccVersion: "2.1.350"
variables:
  - "NO_VERDICT_REASON"
  - "OTHER_ACTIONS_WAIT_NOTE"
-->
${NO_VERDICT_REASON} That is not a judgment that the action is unsafe. If you have other tasks that don't depend on this action, continue working on those. Don't issue it again, and don't try to do the same thing another way. ${OTHER_ACTIONS_WAIT_NOTE}Try it again only if a person asks for it in a later message. When you finish, say in your reply or report what didn't run and why, so that a person can decide whether to ask for it.
