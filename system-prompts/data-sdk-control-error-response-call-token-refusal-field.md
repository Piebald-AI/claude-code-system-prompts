<!--
name: "Data: SDK control error response call_token_refusal field"
description: "Describes the reason and ask fields when the session service didn't relay an MCP call for lack of a usable token."
ccVersion: "2.1.350"
-->
@internal mcp_message only: the session service did not relay the call because it had no good token. Holds `reason` and `ask`, whether a person may be asked.
