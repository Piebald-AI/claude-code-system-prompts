<!--
name: "Data: SDK result message_undelivered field"
description: "Explains whether a message taken by the cloud client couldn't be sent or might have reached the session despite an error."
ccVersion: "2.1.350"
-->
@internal On the result the claude --cloud client writes for a message it took and could not deliver. session_not_opened: nothing was sent. not_sent: this process kept or dropped it, and knows of no unanswered try. send_failed: the session may have the message all the same, which is also how to read an unknown value. Absent on every other result, on the refusal of a frame with a bad uuid or content, and from older producers (docs/desktop-host-contract.md, D16b).
