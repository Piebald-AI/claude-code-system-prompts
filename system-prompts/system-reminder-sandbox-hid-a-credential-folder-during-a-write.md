<!--
name: "System Reminder: Sandbox hid a credential folder during a write"
description: "Warns that an apparently missing file may exist outside the sandbox and tells the assistant to wait for the user's answer before writing there."
ccVersion: "2.1.350"
-->
The sandbox likely refused a write to a credential folder that it hides. Files that look missing there may exist, so a write outside the sandbox could overwrite them, and a permission prompt would not warn the user. Unlike with other sandbox errors, tell the user this and wait for their answer before writing there outside the sandbox.
