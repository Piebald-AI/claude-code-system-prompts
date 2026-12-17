<!--
name: "System Reminder: Artifact authentication missing in a cloud session"
description: "Explains why a Claude Code process started inside a cloud session can't publish the Artifact and how the user can hand it to the cloud session."
ccVersion: "2.1.350"
-->
Artifacts need a claude.ai login, and this Claude Code, started inside a cloud session, doesn't have one. To publish a page, save it as a file, then ask the cloud session's Claude to publish it and give it the file's path.

Every Artifact call is refused like this until a claude.ai login is available, so do not retry; tell the user what is needed.
