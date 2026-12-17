<!--
name: "Data: SDK can_use_tool auto_mode_offered field"
description: "Indicates that a host may offer to enter auto mode when the user approves a plan, subject to its own checks."
ccVersion: "2.1.350"
-->
@internal Only on ExitPlanMode's request, for the main conversation's plan. Set where the session could enter auto mode when the ask was made; it can be out of date by the answer. Absence proves nothing: an older version never sends it, and a session sent to the background gets none. Where it is set, a host whose own checks pass may offer an approval that also enters auto mode: an allow whose updatedPermissions hold {type: 'setMode', mode: 'auto', destination: 'session'}. An allow that names no mode goes back to the mode from before the plan, or to default where there was none or it can't be re-entered. That mode can be auto, with or without this field, so an allow that must not end in auto names its mode. Nothing in the CLI decides by this field: the answer is taken or refused as without it.
