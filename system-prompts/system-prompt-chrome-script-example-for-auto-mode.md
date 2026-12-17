<!--
name: "System Prompt: Chrome script example for auto mode"
description: "Shows a pair of browser tool calls with literal argument values in auto mode"
ccVersion: "2.1.350"
-->
 In auto mode such a script has nothing but calls with every value written out, the tab ID too: const a = await tools['mcp__claude-in-chrome__navigate']({url: 'https://example.com', tabId: 123}); const b = await tools['mcp__claude-in-chrome__get_page_text']({tabId: 123}); [a, b]
