<!--
name: "Data: SDK can_use_tool org_ceiling_ask_only field"
description: "Explains when an organization's ask policy is the only reason a remote MCP tool call still needs approval"
ccVersion: "2.1.337"
-->
@internal Sent in a remote session, for an MCP tool that an organization limits to 'ask'. true = when the frame was built, outside plan mode, server_policy_ask_only would be true but for that limit; where the auto-mode classifier is active, it judged this call of the main conversation and passed it. false = something else asked, or may have. It says nothing of why the organization set the limit, which only the host knows. A host may answer a true with no person only where a person allowed this tool under that limit. Absent wherever a request is listed, mirrored or passed on again, and from older versions.
