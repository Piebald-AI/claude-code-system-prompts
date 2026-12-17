<!--
name: "Data: SDK initialize response resumes_deferred_tool field"
description: "Tells the host that a tool call deferred by a PreToolUse hook will start without a new prompt and still needs stdin open for its callbacks."
ccVersion: "2.1.350"
-->
True when a turn for a tool call that a PreToolUse hook deferred will start with no prompt, and a result follows it. The call's hook callbacks answer over stdin, so a host with nothing to write keeps stdin open until that result. Absent otherwise, and from CLIs that predate this field.
