<!--
name: "System Reminder: Node.js skips the sandbox proxy"
description: "Explains how to rerun a Node.js request through the sandbox's proxy without repeating steps that took effect."
ccVersion: "2.1.352"
-->
If a Node.js program in this sandbox hit that network error: Node's built-in fetch, http and https skip the sandbox's proxy by default, so they cannot reach even allowed hosts. If the output shows that earlier steps took effect (a commit, a version bump, a database write), rerunning the command would do them twice: read the script first and repeat only the failed step. Otherwise, if the request is needed, rerun it in the sandbox with NODE_USE_ENV_PROXY=1 in front of the program (needs Node 22.21+ or 24.5+). Do not retry a host that the sandbox or the user refused. Leave the variable off other commands: it does not help database clients, and it can misroute requests to local servers.
