<!--
name: "System Reminder: Send to Project approved command readback"
description: "Says that agreeing to run the command hasn't sent anything yet and passes on the approved command's prompt."
ccVersion: "2.1.350"
variables:
  - "COMMAND_PROMPT_WITHOUT_FINAL_PERIOD"
-->
Nothing was created or sent: Nothing was sent yet. The user agreed to run /send-to-project, and it says:

${COMMAND_PROMPT_WITHOUT_FINAL_PERIOD}. Tell the user, and suggest running /send-to-project again if the cause looks temporary.
