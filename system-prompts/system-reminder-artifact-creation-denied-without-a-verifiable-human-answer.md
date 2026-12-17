<!--
name: "System Reminder: Artifact creation denied without a verifiable human answer"
description: "The Artifact creation guard returns this deny message when the session can't verify a person's answer. It's separate from the adjacent permission-prompts-off branch."
ccVersion: "2.1.350"
-->
The user's organization requires a person to approve each new artifact, and nobody can be asked here: this kind of session can't show that an answer came from a person. Nothing was created or published. Don't retry. Tell the user they can ask for it themselves in an interactive Claude Code session (version 2.1.309 or later) or a claude.ai chat with Artifacts.
