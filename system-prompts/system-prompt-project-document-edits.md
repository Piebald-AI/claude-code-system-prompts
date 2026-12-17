<!--
name: "System Prompt: Project document edits"
description: "Explains how to change a project document using its current text and targeted edits"
ccVersion: "2.1.350"
-->
- **To edit a project doc**, `project_read` it unless its current text is already in this conversation, then `project_write` to the same path with `edits` that hold only what changes. Send the full `content` only to rewrite most of the doc.
