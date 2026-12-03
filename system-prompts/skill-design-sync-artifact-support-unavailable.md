<!--
name: "Skill: Design-sync artifact support unavailable"
description: "Stops design-sync when the session's Artifact tool can't publish a design system and asks the user to start a new session"
ccVersion: "2.1.334"
variables:
  - "ARTIFACT_TOOL_NAME"
-->
/design-sync publishes to a Design System artifact on claude.ai with the ${ARTIFACT_TOOL_NAME} tool. In this session that tool can't make a Design System artifact or publish files to one. Claude Code checks what this tool can do only once, when it starts, using settings from Anthropic that may not have reached it yet. Tell the user this in plain words, and ask them to start a new session and run /design-sync again. In a terminal, /clear doesn't restart Claude Code, so they need to exit and start it again. If they say /design-sync has stopped at this point before, add that the cause is most likely on Anthropic's side. Change nothing, and sync nowhere else.
