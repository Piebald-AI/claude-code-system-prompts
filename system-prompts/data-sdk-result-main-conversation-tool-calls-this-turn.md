<!--
name: "Data: SDK result main conversation tool calls this turn"
description: "Summarizes the main conversation's tool activity for a turn in which a counted call was refused."
ccVersion: "2.1.350"
-->
@internal The main conversation's tool calls in this turn alone, so that a host can tell a turn that was kept from acting without reading tool names. Not counted: to-do lists, tool search, the host's no-reply tool, a call dropped before it started, a sub-agent's own calls, what hooks do, and the reply's text. Present only if a counted call was refused. Absent on a turn that goes on from an earlier one or that a slash or shell command opened, on a result that covers several turns, and from older producers, so an absent key says nothing.
