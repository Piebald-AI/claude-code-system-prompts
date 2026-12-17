<!--
name: "System Reminder: Code Mode permission refusal with no dialog and a fresh script check"
description: "Explains how the caller can submit a fresh script for its own auto-mode check when no permission card is available."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
This ${TOOL_NAME} call was NOT run. Auto mode checks each piece of code as a whole before it starts, and that check does not cover this call. It needs the user's approval, and no permission prompt can be shown here. Do not get the same effect another way to avoid the approval. You can send this step again in a new piece of code, which gets a check of its own. If it is refused in the same way, tell the user which step needs their approval: they can add a permission rule that allows it with /permissions.
