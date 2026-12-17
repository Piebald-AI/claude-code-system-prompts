<!--
name: "Data: SDK queued_notification control request"
description: "Describes how a backend trigger delivery is buffered, drained, acknowledged, and delivered again after resume."
ccVersion: "2.1.350"
-->
@internal Backend→CLI: a trigger delivery (webhook activity, scheduled trigger, agent message) queued server-side instead of injected as a user turn. The CLI buffers it, nudges the model to call the ReadNotifications tool, and acks the event processed only when it is drained or withdrawn — an unread event redelivers on resume.
