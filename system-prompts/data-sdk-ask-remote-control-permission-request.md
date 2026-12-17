<!--
name: "Data: SDK Ask Remote Control Permission Request"
description: "Outer request description of ask_remote_control_permission, confirmed by the subtype declaration in both builds."
ccVersion: "2.1.350"
-->
@internal Puts a permission card that the host shows itself to Remote Control's clients too, as a can_use_tool request under one fixed tool name. Answered with the first deny, or allow from a checked device, of a client, or with cancel once the host withdraws it by control_cancel_request or sends another initialize. An error means that no client was asked; an older CLI answers an unknown-subtype error.
