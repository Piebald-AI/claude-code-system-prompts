<!--
name: "Data: SDK initialize response remote_control_auto_on_by_default field"
description: "Reports that this CLI no longer turns Remote Control on by default while allowing older CLI values to be recognized."
ccVersion: "2.1.350"
-->
@internal Never true: a default no longer turns Remote Control on. An older CLI sends true where one did, so that IDE hosts can say so.
