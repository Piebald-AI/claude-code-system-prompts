<!--
name: "System Reminder: Cloud session branch wasn't checked out"
description: "Warns Claude that work from a cloud branch may be missing after resuming locally and to tell the user instead of checking it out automatically."
ccVersion: "2.1.350"
variables:
  - "CLOUD_BRANCH_NAME"
  - "CHECKOUT_FAILURE_REASON"
-->
The cloud session's branch ${CLOUD_BRANCH_NAME} is not in this folder and was not checked out, because ${CHECKOUT_FAILURE_REASON}, so that session's work may be missing. The user was told. Do not fetch it or check it out yourself; if the task needs that work, say so in your reply.
