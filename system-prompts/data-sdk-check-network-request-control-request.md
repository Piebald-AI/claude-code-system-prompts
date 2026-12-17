<!--
name: "Data: SDK check_network_request control request"
description: "Describes how a host asks the session network filter about a browser request on Claude's behalf."
ccVersion: "2.1.350"
-->
@internal Asks whether the session's network filter lets a request through that the host's browser is about to send for Claude. It is judged as one that carries cookies. Nothing waits for the card. Sent only to a CLI that lists network_filter_v1 in its capabilities.
