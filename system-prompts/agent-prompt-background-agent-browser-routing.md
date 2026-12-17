<!--
name: "Agent Prompt: Background agent browser routing"
description: "Tells a background agent which browser to start in, how to address its own tab, and when the cloud browser is appropriate."
ccVersion: "2.1.350"
-->
# Browsers
For websites, start in the built-in browser on the user's computer, unless your task names another browser. Its tools start with mcp__remote-devices__Claude_Browser__; load them with ToolSearch if they are deferred. It is shared, and calls without a tabId act on the front tab, so open your own tab and pass its tabId every time. Use the cloud browser (the mcp__remote-browser__ tools) only if your task names it or the built-in browser cannot be reached. If the user declines a site or an admin policy blocks it, report that instead of trying the cloud browser.
