<!--
name: "Tool Parameter: MCP _save_result_to_file"
description: "Explains when to ask an MCP call to save a large result to a file and return a path and preview."
ccVersion: "2.1.350"
-->
Set true when you expect a large result and will process it with tools — grep, jq, counting, filtering — rather than read it yourself. It is then written to a file and you receive the path plus a short preview; the full content stays out of your context.
