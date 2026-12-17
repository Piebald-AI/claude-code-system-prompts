<!--
name: "Data: SDK cancel_async_message response schema"
description: "Describes when cancelling a submitted message can take it out of the queue and when a rerun must still end normally."
ccVersion: "2.1.350"
-->
Result of a cancel_async_message operation. cancelled=true means the message was withdrawn before it was taken for a turn: it was in the queue, or it had been received and was held ahead of the queue, and it will not run. cancelled=false means the message was neither (already dequeued, not received yet, or just then being taken into the queue), or that the request was declined: the uuid is that of the re-run of an interrupted turn which has still to end and also answers for other client messages. The re-run then goes on, and its result names the message. It is not declined once an interrupt that was for that re-run (one without for_user_message_uuids, or one that names a message that the re-run carries; not a send_now, and not the interrupt that a session service sends by itself when a computer is linked) has listed the uuid under still_queued: the re-run is then cancelled, and those other messages with it, each with a terminal cancelled lifecycle.
