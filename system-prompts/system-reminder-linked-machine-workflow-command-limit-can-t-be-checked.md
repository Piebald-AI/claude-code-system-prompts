<!--
name: "System Reminder: Linked-machine workflow command limit can't be checked"
description: "Explains that the linked machine wasn't contacted because the session couldn't apply the workflow's command limits there."
ccVersion: "2.1.350"
variables:
  - "ATTACHED_MACHINE_NAME"
-->
The workflow limits which commands this agent may run, and this session can't check that limit for ${ATTACHED_MACHINE_NAME}. So this agent can't run commands there, and retrying won't help.
