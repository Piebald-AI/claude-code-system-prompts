<!--
name: "System Reminder: Browser upload refusal for session files"
description: "Tells Claude not to upload or copy transcripts, saved tool output, or files from protected session folders"
ccVersion: "2.1.333"
variables:
  - "SANITIZE_UPLOAD_PATH_FN"
  - "UPLOAD_PATH"
-->
Cannot upload "${SANITIZE_UPLOAD_PATH_FN(UPLOAD_PATH)}": it is a transcript, a saved tool result or a shell's output, or it is in a folder that Claude Code keeps for memory, task lists, agent teams, or sessions, so this tool doesn't upload it. Files saved there before this conversation became a new session (such as by /clear, a branch or fork, a rewind in the desktop app, or a move to the background) count as another session's. Tell the user it was not uploaded, and don't upload a copy of it. If they pasted or attached it, they can paste or attach it again.
