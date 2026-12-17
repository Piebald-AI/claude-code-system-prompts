<!--
name: "Data: SDK can_use_tool checked_call_ask_only field"
description: "Indicates whether a local host's checked MCP call asked only because no rule allowed the tool, with no other prompt reason or settings read error."
ccVersion: "2.1.350"
-->
@internal Sent only to the program that started this process on the same computer, on the ask that its mcp_call with check_permissions raises. true = when the frame was built, nothing asked for a person but the default prompt for a tool that no rule allows: every test of server_policy_ask_only passed, no policy that the host pushed asks, and every settings file was read without an error. false = something else asked, or may have. It says nothing of who made the call or whose server the tool is: the host must know. A host that answers a true with no person allows that call alone and saves no rule. Absent wherever a request is listed, mirrored or passed on again, and from older versions.
