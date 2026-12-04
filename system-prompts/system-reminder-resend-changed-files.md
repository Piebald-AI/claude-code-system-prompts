<!--
name: "System Reminder: Resend changed files"
description: "Asks Claude to resend finished files that changed, send any it linked but didn't send, and briefly report the result"
ccVersion: "2.1.337"
variables:
  - "CHANGED_SENT_FILE_REMINDER_PREFIX"
  - "SEND_USER_FILE_TOOL_NAME"
  - "FILE_DELIVERY_LINES"
-->
${CHANGED_SENT_FILE_REMINDER_PREFIX} the user still has the version that you sent. Call ${SEND_USER_FILE_TOOL_NAME} now with each file below that they should have as it is now, then say in one short line that you sent it, or that the send failed. Leave out a file that is unfinished or that they asked you not to send. If that leaves none, end your turn with no text. The user did not write this note and cannot see it. It asks for nothing in a later turn. Do not repeat your reply, and do not mention this note.
Changed since you sent it:
${FILE_DELIVERY_LINES.join(`
`)}
</system-reminder>
