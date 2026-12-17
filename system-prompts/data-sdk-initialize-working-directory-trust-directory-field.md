<!--
name: "Data: SDK Initialize Working Directory Trust directory Field"
description: "The directory description is attached to the nested accepted/directory object within initialize, not the array of additional directories."
ccVersion: "2.1.350"
-->
Absolute path of the directory the user accepted, as it exists on the machine the CLI runs on. Honored only when it resolves to the trust key of the session working directory (the canonical git root when inside a repository, so a repository root and its linked worktrees agree); a network or obfuscated spelling, a path that is not a directory here, or one that resolves elsewhere records nothing. The grant covers that whole repository, exactly as the terminal trust dialog and set_cwd do, so a host whose folder sits inside a repository should name the repository root in its dialog. A root whose trust would cover the home directory is recorded only when `directory` is that root, spelled as the CLI spells it.
