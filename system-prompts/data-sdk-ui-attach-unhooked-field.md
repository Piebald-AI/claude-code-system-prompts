<!--
name: "Data: SDK UI attach unhooked field"
description: "Tells supported remote clients which components currently have no matching plugin render hook. Present in both builds."
ccVersion: "2.1.350"
-->
@internal The components no loaded plugin hooks `ui.render` for now: the surface may read it as a `hooked: false` answer for each. Sent over the remote transport of `claude -p` and over Remote Control, not to an SDK host over stdin and stdout. If absent, the surface asks as before.
