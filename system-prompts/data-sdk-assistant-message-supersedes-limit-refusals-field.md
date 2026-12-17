<!--
name: "Data: SDK assistant message supersedes_limit_refusals field"
description: "Describes how SDK clients remove earlier usage-limit refusals without showing a failure. Present in both builds."
ccVersion: "2.1.350"
-->
@internal Uuids of the messages in which a usage limit refused the turn before this one. Remove them when this message arrives, and draw no failure for that turn's result. Not in `supersedes`, because released iPhone apps would draw a failure of their own for the result.
