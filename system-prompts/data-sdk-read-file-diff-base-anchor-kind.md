<!--
name: "Data: SDK read_file diff_base anchor kind"
description: "Explains how a client reads the version of a file from the old side of a workspace diff."
ccVersion: "2.1.350"
-->
The old side of a get_workspace_diff row: the file as commit `rev` of diff_root's repository holds it, not the file on disk. `path` is the row's old path from the repository's root. The read rules and working folders judge that path, whether or not a file is there now. Refused where there is no git repository, where the commit has no plain file there, for a file over 10,000,000 bytes, and by a tool container. A CLI that knows anchors but predates this kind refuses it.
