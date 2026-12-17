<!--
name: "Data: SDK list_permission_rules liveReply field"
description: "Documents when a permission rules reply is sent live rather than stored, and what happens if it is too large."
ccVersion: "2.1.350"
-->
When true, the success reply goes out as `mcp_status`'s `liveReply` says, and so is not stored. It is cut all the same. A reply too large for that comes back as a live error. Send it only to a worker whose system/init lists the capability `permission_rules_live_reply_v1`: another stores the reply.
