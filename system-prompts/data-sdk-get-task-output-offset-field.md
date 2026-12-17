<!--
name: "Data: SDK get_task_output offset field"
description: "Describes paging an agent transcript from a byte offset in Claude Desktop. Present in both builds."
ccVersion: "2.1.350"
-->
@internal From Claude Desktop's Code tab, with an agent's task_id: output is the next whole lines of the agent's transcript from this byte on (about 1 MiB; empty at the end), and total_bytes is the offset after them.
