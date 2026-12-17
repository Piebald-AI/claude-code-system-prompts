<!--
name: "Data: Grep Output cwd Field"
description: "Named field on the Grep output schema for the base path of the search result, distinct from the request's path input."
ccVersion: "2.1.350"
-->
@internal The folder that the relative paths in filenames and content start from, on the machine that ran the search. Reported only in a session that the VS Code extension started, or the desktop app's Code tab, there only where it is not the session's own folder. Absent for an empty result, a script's call, a call that a person's computer serves to a remote session, and from older builds.
