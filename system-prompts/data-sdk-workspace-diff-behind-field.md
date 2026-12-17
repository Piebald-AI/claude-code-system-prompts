<!--
name: "Data: SDK workspace diff behind field"
description: "Named workspace diff count for base branch commits missing from HEAD. The schema binds the description to behind."
ccVersion: "2.1.350"
-->
How many commits of the base branch HEAD lacks. It counts origin's copy of that branch as last fetched, or the local branch where there is no such copy. Absent at 0, where not known, and from Claude Code versions that predate it.
