<!--
name: "Tool Parameter: Self-hosted runner spawn local base directory"
description: "Explains the runner's default base folder and why a folder writeable by the current session is refused."
ccVersion: "2.1.350"
-->
Always passed to the runner (its built-in default of /workspace is unwritable on laptops). Default: a new folder in ~/claude-runner-workspace. One that this session may write is refused.
