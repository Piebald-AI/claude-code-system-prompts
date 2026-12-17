<!--
name: "Data: SDK tool allow updatedInput field"
description: "Explains when an allow response substitutes tool input and how to stop a call instead."
ccVersion: "2.1.350"
-->
The input to run instead of the input in this request. To run the input in this request, leave this out. Either way, Claude Code can still refuse the call, for example for a changed input sent over the network. An empty object doesn't remove the arguments. To stop a call, deny it.
