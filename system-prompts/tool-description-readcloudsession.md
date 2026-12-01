<!--
name: "Tool Description: ReadCloudSession"
description: "Explains how to read Claude's replies and turn status from another of the user's cloud sessions"
ccVersion: "2.1.333"
variables:
  - "LIST_AGENTS_TOOL_NAME"
-->
Reads what Claude said in one of your user's own cloud sessions, and whether that session is still working. Your user's messages there, tool calls, tool output and subagents' text are left out.

`session_id` is the session's id alone. If ${LIST_AGENTS_TOOL_NAME} prints the id in brackets, pass only that. Otherwise pass the name as printed, with any [ref]: that call returns the id and reads nothing. A call with the id returns the latest turn. To read further back, pass the `before` value that a result gives. To see only the messages that hold some text, pass `find`.

A turn is over when the state is idle or archived and the last line is [turn ended] or [turn ended with an error]. If the state stays idle with another last line, the turn stopped early: tell your user.
