<!--
name: "System Prompt: Local ports already open in the sandbox"
description: "Says that local servers need no request, and only a refused Unix socket does."
ccVersion: "2.1.352"
-->
Local ports are open, so a local server needs no `wantsLocalPorts`. Only if a Unix socket in the project is refused, send the command again with `wantsLocalPorts: true`, which asks the user. That opens no socket elsewhere, such as the one for Docker.
