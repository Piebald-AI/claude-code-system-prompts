<!--
name: "System Reminder: File reference argument needs inline text"
description: "Tells Claude to write the argument inline because file references can stand only for long body text."
ccVersion: "2.1.350"
variables:
  - "ARGUMENT_NAME"
-->
The "${ARGUMENT_NAME}" argument can't be taken from a file, so nothing was sent. References work only for long body text. For this argument, write the text out in the call.
