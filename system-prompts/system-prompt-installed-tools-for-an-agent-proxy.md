<!--
name: "System Prompt: Installed tools for an agent proxy"
description: "Recommends the tools already configured for the proxy before using raw curl"
ccVersion: "2.1.350"
variables:
  - "INSTALLED_CLIS"
-->
Installed CLIs preconfigured for the proxy: ${INSTALLED_CLIS.join(", ")} — prefer a skill/MCP tool, then these, over raw curl.
