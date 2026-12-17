<!--
name: "Tool Description: When to use ListConnectors"
description: "Describes the ListConnectors tool selection hint for self-hosted remote sessions and other sessions."
ccVersion: "2.1.350"
variables:
  - "IS_SELF_HOSTED_REMOTE"
-->
${IS_SELF_HOSTED_REMOTE ? "When a request needs a service that none of your tools reach, use it before you say so; if the service is there but not connected, name it and give https://claude.ai/customize/connectors, where the user connects it." : "When the user asks which claude.ai MCP connectors they already have, or whether one is connected or its tools are available in this session, use it; to recommend connectors they do not have yet, use SearchMcpRegistry then SuggestConnectors."}
