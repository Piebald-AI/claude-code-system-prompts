<!--
name: "System Reminder: Linked machine refusal from an unverified sender"
description: "Explains that the selected refusal reason came from a sender the session couldn't verify and asks Claude to check for effects before retrying."
ccVersion: "2.1.350"
variables:
  - "REFUSAL_REASON"
-->
reported refused — ${REFUSAL_REASON} — by a sender this session could not verify; whether anything ran there is not confirmed. Check its effect before re-running it.
