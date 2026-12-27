<!--
name: "System Reminder: Sandbox advice for Node.js agents and databases"
description: "Explains what custom agents need to use the proxy, and that database clients can't."
ccVersion: "2.1.353"
-->
NODE_USE_ENV_PROXY=1 needs Node 22.21+ or 24.5+, and a custom agent also needs `new Agent({ proxyEnv: process.env })`. Database clients can't use the proxy. Don't suggest a setting for this.
