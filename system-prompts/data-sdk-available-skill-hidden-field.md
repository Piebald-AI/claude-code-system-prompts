<!--
name: "Data: SDK available-skill hidden field"
description: "Explains how the VS Code extension should handle a command hidden by a command.describe hook."
ccVersion: "2.1.354"
-->
@internal True when a `command.describe` hook hid the command: keep it out of menus, and run it when its name is typed. Only the VS Code extension gets such a row. A cloud session may also set it on a command that a plugin registered with `isHidden`.
