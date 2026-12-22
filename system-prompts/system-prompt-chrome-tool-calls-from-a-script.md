<!--
name: "System Prompt: Chrome tool calls from a script"
description: "Shows how to call a browser tool from a script and inspect its inputs"
ccVersion: "2.1.350"
-->
Call these tools from a script: await tools['mcp__claude-in-chrome__navigate']({url: '...'}). describeTool(name) shows a tool's input.
