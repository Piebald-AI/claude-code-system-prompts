<!--
name: "Data: SDK cancel_async_message request"
description: "Documents when a queued async message or a scheduled run notification can be withdrawn by identifier."
ccVersion: "2.1.350"
-->
Drops a pending async user message by uuid: one in the command queue, or one received and held ahead of the queue. No-op if already dequeued for execution. Also drops the unread queued notification of a retried scheduled run, unless a turn that nobody has interrupted is about to read it. Also a no-op, on a worker that recognises held messages, for the queued re-run of an interrupted turn while that re-run also answers for other client messages, which cancelling it would close though nobody withdrew them; see the response.
