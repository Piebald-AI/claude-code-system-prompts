<!--
name: "Data: SDK worker_shutting_down begun_message_ids field"
description: "Describes which message identifiers a cloud worker passes to the next worker when a turn moves or stops at a permission card."
ccVersion: "2.1.350"
-->
@internal Only from a claude-code-server worker in a claude.ai chat of Claude Code Remote's own, where it leaves the next worker a turn that stopped between two model calls (reason turn_moved) or at a permission card (reason card_left_open): the begun_message_ids of the result that this worker does not send. A turn left at a card has no list if a response was still coming or a sub-agent still ran.
