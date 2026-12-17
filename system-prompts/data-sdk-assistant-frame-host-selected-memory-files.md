<!--
name: "Data: SDK assistant frame host-selected memory files"
description: "Marks assistant frames whose model request included memory files the host selected without a tool call."
ccVersion: "2.1.350"
-->
@internal The API request for this frame's response carried memory files that the host picked for a message, with no tool call, and that no reply had followed yet. Set on each main-loop frame of that response. Names no file. A frame that a plugin built can lack it. Older CLI versions never send it, and a CLI that rebuilt its history from SDK frames does not send it when it replays that history. An absent key states nothing. Wrapper-level sibling — never inside `message.content` — so it is not replayed to the model.
