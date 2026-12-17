<!--
name: "Data: Code review startup token file descriptor error"
description: "Stderr error printed when a code review run does not get its two tokens on file descriptors 4 and 5, listing runner version, exec wrapper and token variable causes"
ccVersion: "2.1.350"
-->
[code review] Not starting: in a code review Claude Code must get its two tokens on file descriptors 4 and 5, announced by CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR and CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR, and have neither CLAUDE_CODE_SESSION_ACCESS_TOKEN nor CLAUDE_CODE_OAUTH_TOKEN in its environment. Either the self-hosted runner is older than this Claude Code (update the runner); or an --exec-path wrapper closed or reused descriptor 4 or 5, dropped an announcement or set a token variable; or one of the review's commands started Claude Code with --sdk-url or a token variable (use ANTHROPIC_API_KEY there).
