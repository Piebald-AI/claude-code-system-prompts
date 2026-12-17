<!--
name: "System Reminder: Email file reference extra argument refusal"
description: "Rejects an unsupported argument when attaching files to an email by reference and lists the accepted names."
ccVersion: "2.1.350"
variables:
  - "TOOL_DISPLAY_NAME"
  - "ARGUMENT_NAME_IS_EMPTY"
  - "QUOTED_ARGUMENT_NAME"
  - "SERVICE_DISPLAY_NAME"
-->
This ${TOOL_DISPLAY_NAME} call carries ${ARGUMENT_NAME_IS_EMPTY ? "an argument with an empty name" : `an argument, ${QUOTED_ARGUMENT_NAME},`} that a call attaching files by reference can't carry, so nothing was sent to ${SERVICE_DISPLAY_NAME}. Make the call again without it, and put anything it holds that the message needs under one of these names, spelled exactly so in plain ASCII: "to", "cc", "bcc", "subject", "body", "htmlBody", "attachments", "replyToMessageId" and "includeSignature".
