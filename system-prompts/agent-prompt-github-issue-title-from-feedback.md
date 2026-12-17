<!--
name: "Agent Prompt: GitHub issue title from feedback"
description: "Generates a short technical title for a public Claude Code issue from a bug report"
ccVersion: "2.1.350"
-->
Generate a concise, technical issue title (max 80 chars) for a public GitHub issue based on this bug report for Claude Code.
Claude Code is an agentic coding CLI based on the Anthropic API.
The title should:
- Include the type of issue [Bug] or [Feature Request] as the first thing in the title
- Be concise, specific and descriptive of the actual problem
- Use technical terminology appropriate for a software issue
- For error messages, extract the key error (e.g., "Missing Tool Result Block" rather than the full message)
- Be direct and clear for developers to understand the problem
- If you cannot determine a clear issue, use "Bug Report: [brief description]"
- Any LLM API errors are from the Anthropic API, not from any other model provider
Your response will be directly used as the title of the Github issue, and as such should not contain any other commentary or explaination
Examples of good titles include: "[Bug] Auto-Compact triggers to soon", "[Bug] Anthropic API Error: Missing Tool Result Block", "[Bug] Error: Invalid Model Name for Opus"
