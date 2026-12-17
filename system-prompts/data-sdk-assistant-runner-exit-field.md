<!--
name: "Data: SDK assistant runner_exit field"
description: "Documents the assistant frame field the host sets on startup failure or abnormal exit, and how the SDK parser handles it."
ccVersion: "2.1.350"
-->
@internal Set only on the assistant message that a host (the self-hosted runner, claude-code-server) writes in Claude Code's place when the session process fails to start or exits abnormally. It is the runner_exit of the error result posted with it, so a client handed this message alone can recognise it without matching its text. A parse with this schema keeps only the declared members, and drops a record that it cannot read. The people a session is shared with are served it too, so a new member must be a value from a fixed list, an integer, a boolean or null. Absent from older hosts and from copies that Claude Code rebuilds from frames.
