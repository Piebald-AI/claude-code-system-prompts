<!--
name: "System Reminder: Agent checks for a child session before retrying"
description: "After a start tool returns an error, tells Claude where to check for a session that might already exist before trying again."
ccVersion: "2.1.350"
variables:
  - "START_TOOL_ERROR_LINES"
  - "ASK_USER_TO_CHECK_SESSIONS_ON_WEB"
  - "IS_DESKTOP_SESSION"
-->
${START_TOOL_ERROR_LINES.length ? START_TOOL_ERROR_LINES.join("\n") + "\n" : ""}If that was a timeout or a lost connection, a session may exist all the same: ${ASK_USER_TO_CHECK_SESSIONS_ON_WEB ? "ask the user to look at claude.ai/code" : "look with list_sessions"} before trying again.${IS_DESKTOP_SESSION ? "" : " Otherwise leave out `isolation` to run the agent here."}
