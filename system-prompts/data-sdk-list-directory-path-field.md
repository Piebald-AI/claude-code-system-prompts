<!--
name: "Data: SDK list_directory path field"
description: "Describes how the SDK list_directory request interprets relative or additional-directory paths."
ccVersion: "2.1.350"
-->
Directory to list, relative to the workspace root: the project root of the session, which is the directory the session was started in or, for a worker started ahead of its session, claimed for. A `cd` in the shell, entering a worktree, or a set_cwd after the first turn does not move it. "" or "." lists the root itself. "/" is the only separator and 1024 UTF-16 code units the most. An absolute path is listed at or below a folder of the additional_directories of system/init that lies apart from the workspace root. Other absolute paths are refused as invalid_path, and so are drive, UNC and ".." paths and a path with a backslash: a name that contains one cannot be listed. Some other names are refused as unsupported_name, for example one that ends in a dot or a space.
