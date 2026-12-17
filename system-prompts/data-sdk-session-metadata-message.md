<!--
name: "Data: SDK session_metadata message"
description: "Describes the frame that gives an SDK host the session's published artifacts, goal, model, effort, and mode."
ccVersion: "2.1.350"
-->
@internal Session facts for an SDK host, under the keys of the session server's external_metadata. `artifacts` is the session's published-artifact list less `type_id`, whole list on each change, null once empty: it lets the host keep the per-session summary a cloud session gets, without reading transcript rows. `goal` is the /goal, null once cleared; Claude Desktop's Code tab only. `model` and `effort_level` come for a pick that Claude made with its SwitchModel tool. They and `permission_mode` also come in a session whose host enabled Remote Control, for a pick that a remote client made. An absent key says nothing.
