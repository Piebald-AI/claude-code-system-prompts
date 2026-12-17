<!--
name: "Tool Description: GitStatusCheck"
description: "Describes the Git state summary used by auto mode and says the assistant shouldn't call it itself."
ccVersion: "2.1.350"
-->
Reads the git state of the session's current folder, in the form auto mode's requests carry it: the folder, the repository root, whether the tree is clean and, when they were read, counts of changed files, a list of them, the branch and the remotes. Claude Code runs this tool when auto mode asks for it, so don't call it yourself. A result with status null says nothing about the working tree.
