<!--
name: "System Reminder: Code Mode permission refusal with no dialog and no retry"
description: "Explains why repeating the script won’t make a call that needs approval run."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
This ${TOOL_NAME} call was NOT run. Auto mode checks each piece of code as a whole before it starts, and that check does not cover this call. It needs the user's approval, and no permission prompt can be shown here. The same call in a new piece of code would be refused in the same way. Do not get the same effect another way to avoid the approval. Go on with other work and tell the user which step needs their approval: they can add a permission rule that allows it with /permissions.
