<!--
name: "Data: SDK task notification report_message_uuids field"
description: "Lists subagent message IDs already included in a task report so hosts can avoid showing the same text twice."
ccVersion: "2.1.350"
-->
@internal The uuids of the subagent's `assistant` messages whose text is the report in `summary` or in the result of the call that waits for the run. A host that shows the report may leave them out, so that the words show once. A later notification for the same task_id replaces the list.
