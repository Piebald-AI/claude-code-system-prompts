<!--
name: "System Reminder: Sandbox advice for WebSockets"
description: "Explains why the proxy drops WebSockets to inspected hosts and suggests the HTTP API."
ccVersion: "2.1.353"
-->
The proxy drops WebSockets to a host whose HTTPS it inspects, even an allowed one, and the user isn't asked. `curl -v` shows sandbox-runtime as the issuer of such a host's certificate. For any other host, look at the server instead. For an inspected one, use its HTTP API or tell the user, and don't suggest a setting or a way around the inspection, which the host's rules need.
