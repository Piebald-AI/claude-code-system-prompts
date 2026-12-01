<!--
name: "System Reminder: Attachment refusal for session files"
description: "Tells Claude not to attach or copy transcripts, saved tool output, or files from protected session folders"
ccVersion: "2.1.333"
variables:
  - "ATTACHMENT_PATH"
  - "ATTACH_TOOL_CONTEXT"
-->
Cannot attach "${ATTACHMENT_PATH}": it is a transcript, a saved tool result or a shell's output, or it is in a folder that Claude Code keeps for memory, task lists, agent teams, or sessions, so this tool doesn't attach it. Files saved there before this conversation became a new session (such as by /clear, a branch or fork, a rewind in the desktop app, or a move to the background) count as another session's. Tell the user it was not attached, and don't attach a copy of it. If they pasted or attached it, they can paste or attach it again. ${ATTACH_TOOL_CONTEXT.words.nothingDone}
