<!--
name: "System Reminder: Node.js version check for the sandbox proxy"
description: "Checks the Node.js version first, because older ones can't use the sandbox's proxy."
ccVersion: "2.1.353"
-->
If a Node.js program hit that network error, run `node --version; printenv NODE_USE_ENV_PROXY`. Node uses the sandbox's proxy only on 22.21+ or 24.5+, so an older one can't reach even allowed hosts: suggest upgrading it. The sandbox normally sets NODE_USE_ENV_PROXY=1 already, so add it only if it is missing. A custom agent also needs `new Agent({ proxyEnv: process.env })`, and database clients can't use the proxy. Repeat only the failed step, and do not retry a host that the sandbox or the user refused.
