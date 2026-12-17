<!--
name: "Tool Description: Cloud session transcript reader"
description: "Describes transcript pagination for a cloud session, including how to recover truncated rows."
ccVersion: "2.1.350"
-->
Reads one of your user's own cloud sessions: messages, tool calls and tool output, without its subagents'.

A call with no cursor returns the newest messages. `limit` counts events that are not shown too, and a page has one size budget, so a higher one reaches further back and a lower one cuts less. A page can be short or empty while its last line says more pages: pass its first id as `before_id` to read further back, or its last id as `after_id` for newer messages. Indented lines come from that session. If the newest row is not a turn's end, the session is still working or stopped early. A row marked "start only" was cut. A smaller `limit` shows more of it, up to about 15,000 characters; past that, tell your user the rest is in the session.
