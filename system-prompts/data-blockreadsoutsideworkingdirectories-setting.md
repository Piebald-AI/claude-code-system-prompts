<!--
name: "Data: blockReadsOutsideWorkingDirectories setting"
description: "Refuses file-tool reads outside the working directories and applies corresponding checks to shell commands across permission modes."
ccVersion: "2.1.352"
-->
Refuse file-tool reads (Read, Grep, Glob, LSP) outside the working directories in every permission mode; true in any settings source wins. No allow rule lifts it. Also binds shell commands: one that names a path outside them is asked about (in auto mode, the classifier may decide instead), and the sandbox, where it is on, denies such reads.
