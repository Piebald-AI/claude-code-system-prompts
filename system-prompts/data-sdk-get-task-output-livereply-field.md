<!--
name: "Data: SDK get_task_output liveReply field"
description: "Requests live replies about a task for currently connected clients without saving those replies to session history"
ccVersion: "2.1.350"
-->
@internal With an agent's task_id, on a Remote Control session whose newest system/init lists agent_messages_v1: in place of all that this request does otherwise, the agent's messages are sent, in replies under this request_id that go to the clients attached at that moment and are not stored. Without after or before, the newest of them. A last reply says done, or unavailable. Of a task that is no agent, agent_messages_v1 promises nothing. On a claude-code-server worker, and on a session whose newest system/init lists get_task_output_live_reply_v1, with a shell's or Monitor's task_id: the success reply carries live_only: true, goes only to the clients attached at that moment and is not stored. A refusal is stored.
