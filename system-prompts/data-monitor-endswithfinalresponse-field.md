<!--
name: "Data: Monitor endsWithFinalResponse field"
description: "Indicates that a monitor stops at its caller's final reply and can't emit another event."
ccVersion: "2.1.350"
-->
True when the monitor is stopped at its caller's final response (a synchronous subagent's), so no event can follow that.
