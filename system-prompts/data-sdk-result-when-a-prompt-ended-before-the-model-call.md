<!--
name: "Data: SDK result when a prompt ended before the model call"
description: "Reports how a submitted prompt ended before reaching the model, without including hook text."
ccVersion: "2.1.350"
-->
@internal Set when the prompt of this turn ended ahead of its model call, with two members of the informational message's prompt_submit_outcome. No text of a hook is here. Absent on a turn that goes on from an earlier one (a resume, a handed-off or copied turn, an answer to an earlier permission prompt, a deferred call), on a background message (a timer, a task's report, another session's message), on a message that asked for no model call of its own, on a compaction, on a result that covers several turns, and from older producers.
