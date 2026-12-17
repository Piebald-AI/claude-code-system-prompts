<!--
name: "Data: SDK can_use_tool mcp_elicitation field"
description: "Carries a background MCP task's question and the details the host needs to answer that question."
ccVersion: "2.1.350"
-->
@internal Only on the card that McpTaskShowQuestion leaves for a background MCP task's question: that question, in the fields of an 'elicitation' request. A host that draws it answers with behavior 'allow' and, beside it, action ('accept' or 'decline'), content, this question_digest, toolUseID and toolName 'McpTaskShowQuestion', without which an older version could take that allow for another tool's. A plain allow has the question asked as an 'elicitation' request, and a deny sends the server nothing. Untrusted text; escape before display.
