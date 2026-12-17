<!--
name: "Data: SDK ask_remote_control elicitation request"
description: "Describes how a host sends an MCP question to Remote Control clients and how the first answer or cancellation resolves it."
ccVersion: "2.1.350"
-->
@internal Puts an MCP server's question that the host shows to Remote Control's clients too, as an elicitation request. Answered with the first client's accept or decline, or with cancel once the host withdraws it by control_cancel_request or, with no elicitation_request_id, sends another initialize. An error means that no client was asked; an older CLI answers an unknown-subtype error.
