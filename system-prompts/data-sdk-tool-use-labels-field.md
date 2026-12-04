<!--
name: "Data: SDK tool_use_labels field"
description: "Supplies the client with display labels for a tool call while it's running and when it succeeds or fails"
ccVersion: "2.1.337"
-->
@internal Row text for this message's tool_use blocks, keyed by block id: what a client shows while the call runs, once it is done, and if it fails (e.g. 'Listing scheduled prompts' / 'Listed scheduled prompts' / 'Failed to list scheduled prompts'). A declared tool's words are in the language its host wrote them in, and a built-in tool's are English. A block with no entry keeps the client's own wording. A tool has an entry where its tools/list entry declares usable words in `_meta` key anthropic/toolUseLabel and Claude Code accepts its host's statement that the server is Anthropic's. Behind a flag, built-in tools that clients may have no words for also have an entry, as does a ToolSearch call that names connectors; these can quote the call's input, masked and cut to 100 characters. Each entry is written before the call runs, so the result can contradict it. Absent from older CLI versions. Wrapper-level sibling — never inside `message.content` — so it is not replayed to the model.
