<!--
name: "Data: SDK get_workspace_diff no_git field"
description: "Explains when a host can request a workspace diff without starting Git."
ccVersion: "2.1.350"
-->
@internal Starts no git: where only git could answer, diff is null. Send it only to a process that lists the capability `workspace_diff_no_git_v1` in its reply to initialize. Any other ignores it and may run git.
