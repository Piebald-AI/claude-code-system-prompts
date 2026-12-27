<!--
name: "System Reminder: Sandbox advice for DNS lookups"
description: "Says that a failed lookup doesn't mean the host is down, and suggests other checks."
ccVersion: "2.1.353"
-->
That doesn't mean that the network or the host is down. curl can check a web server through the proxy. If you gave a full path, try plain dig or nslookup, which may use the proxy. Don't suggest a setting for this.
