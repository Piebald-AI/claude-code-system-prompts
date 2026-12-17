<!--
name: "Data: SDK worker_shutting_down worker_epoch field"
description: "Explains why the worker epoch accompanies message identifiers during a handoff."
ccVersion: "2.1.350"
-->
@internal Beside begun_message_ids: the epoch of the worker that wrote them, since the row can be stored behind the next worker's first rows.
