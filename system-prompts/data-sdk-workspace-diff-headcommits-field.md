<!--
name: "Data: SDK workspace diff headCommits field"
description: "Named workspace diff HEAD history field; the tool's schema describes its first-parent limit and eligible checkouts."
ccVersion: "2.1.350"
-->
The full ids of HEAD and its nearest first-parent ancestors, newest first, 10 at most. Like behind, it is sent only for the session's own git checkout, and by a tool server only where trust is saved for its folder. Absent before the first commit, where git failed, and from Claude Code versions that predate it.
