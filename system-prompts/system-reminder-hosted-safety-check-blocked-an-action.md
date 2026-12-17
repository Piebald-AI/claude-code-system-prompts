<!--
name: "System Reminder: Hosted safety check blocked an action"
description: "Tells Claude how to report an automatic safety refusal and when a new user request can be checked."
ccVersion: "2.1.350"
variables:
  - "SAFETY_REFUSAL_PREFIX"
  - "CHECK_EXPLANATION"
  - "WHAT_TO_REPORT_ABOUT_THE_CHECK"
-->
${SAFETY_REFUSAL_PREFIX}${CHECK_EXPLANATION}. If you have other tasks that don't depend on this action, continue working on those. Don't try to do the same thing another way. When you finish, say in your reply or report what you wanted to do and ${WHAT_TO_REPORT_ABOUT_THE_CHECK}, so that a person can decide whether to ask for it. Tell them that, if they still want it, they may be able to clear the block by asking again in a message that names the action and what it acts on. Try it again only if a person asks for it in a later message. Each time a person asks for it in a later message, call the tool again, however many times it was refused before. The check will judge it again.
