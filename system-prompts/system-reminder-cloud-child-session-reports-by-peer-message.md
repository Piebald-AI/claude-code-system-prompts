<!--
name: "System Reminder: Cloud child session reports by peer message"
description: "Tells the parent agent about the child session’s checkout, how it reports back, and which controls can stop it."
ccVersion: "2.1.350"
variables:
  - "OPTIONAL_MESSAGING_INSTRUCTION"
-->
It has a fresh checkout of this session's repositories from their default branches. It can fetch other work only from a pushed branch that you name to it.
It was asked to message this session when it is done or blocked, and its result is unknown until then. No task notification will come, and TaskStop does not stop it: get_session and list_events show its state, interrupt_session stops its current turn, and archive_session stops it.${OPTIONAL_MESSAGING_INSTRUCTION}
