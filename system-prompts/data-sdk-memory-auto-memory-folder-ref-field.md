<!--
name: "Data: SDK memory auto_memory.folder_ref field"
description: "Describes the server folder reference shown when the notes moved to the account."
ccVersion: "2.1.350"
-->
The server's opaque id for the folder that the memories moved to, or 'general' for a chat without a folder. Sent only with `folder_state` 'moved'; absent where the login or the project is no longer the one that moved, and from a CLI that predates this field. It grants no access. Keep it out of logs.
