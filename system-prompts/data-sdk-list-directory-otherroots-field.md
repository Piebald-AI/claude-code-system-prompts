<!--
name: "Data: SDK list_directory otherRoots field"
description: "Explains which additional directories the root listing can report and which are left out."
ccVersion: "2.1.350"
-->
Only in the answer to the path "": the folders of the additional_directories of system/init that lie apart from the workspace root, as absolute paths that `path` may name. One that lies in another, that a Read rule hides, or that a self-hosted runner made for the session is left out. None is read first: one may be missing, empty or refused. Absent where there is no such folder, where system/init leaves that field out, from a session that reads through a tool container, and from a CLI that predates it.
