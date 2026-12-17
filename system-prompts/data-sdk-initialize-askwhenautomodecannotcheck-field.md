<!--
name: "Data: SDK Initialize askWhenAutoModeCannotCheck Field"
description: "Initialize request option for forwarding an approval question to a host when the automatic check isn't available."
ccVersion: "2.1.350"
-->
Where auto mode's safety check isn't available, such as behind a gateway that drops it, send the call to can_use_tool, marked auto_mode_unchecked, instead of refusing it. Declare it only where a person answers: a host that allows everything runs the call with no check. Calls stay refused when the check fails or times out, and under auto mode deny rules. First-attached-client-wins on multi-client sessions; later initializes do not change it.
