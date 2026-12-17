<!--
name: "Data: SDK memory auto_memory.folder_state field"
description: "Describes the folder state for local memory moved to the account and what a host can infer from it."
ccVersion: "2.1.350"
-->
'moved' where, as this process last looked, the memories were moved out of the auto-memory folder. It is sent whatever `enabled` says, and doesn't say that this session or login can reach them. Absent otherwise and from a CLI that predates this field; absent doesn't promise a usable folder, which also needs the 'auto' row in `folders`. An open set: take any value but 'active' as a folder not to use.
