<!--
name: "Data: SDK list_directory result absPath field"
description: "Describes how a directory listing reports its path, including older and redacting clients."
ccVersion: "2.1.350"
-->
The directory that was listed, as an absolute path: the workspace root, then the request path, so "" gives the root itself, or a request path that is absolute. A `cd` in the shell does not move it. Exception: a lane that redacts what it persists (a Remote Control bridge worker, a tenant worker) gets the request path as it was sent, which is never absolute. An older CLI that answers list_directory leaves the field out: the path is then built as the request text says, from the `cwd` of the first system/init message and the request path.
