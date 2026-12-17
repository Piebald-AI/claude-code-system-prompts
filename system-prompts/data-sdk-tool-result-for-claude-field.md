<!--
name: "Data: SDK Tool Result for_claude Field"
description: "The field on nested tool-result metadata marks lines for the model alone."
ccVersion: "2.1.350"
-->
@internal The parts of the tool_result's text that are notes for Claude alone, each spelled as it stands in one text block. A host leaves the first place of each out of what it draws, or folds it, and keeps it in a copy of the whole result. Only Anthropic's Docs and Artifacts servers and Claude Code itself can name such notes. It is stored and sent as file_refusal is. It is absent where a hook or a plugin changed the result, for a call inside a script, and from older builds. A host takes it only from a row that it knows to be this process's, since a client can post rows too.
