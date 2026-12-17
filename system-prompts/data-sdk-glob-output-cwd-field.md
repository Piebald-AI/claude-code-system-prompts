<!--
name: "Data: SDK Glob output cwd field"
description: "Defines the origin directory of relative paths the Glob tool reports in some editor and desktop sessions."
ccVersion: "2.1.350"
-->
@internal The folder that the relative paths in filenames start from, on the machine that ran the search. Reported only in a session that the VS Code extension started, or the desktop app's Code tab, there only where it is not the session's own folder. Absent for an empty list, a script's call, a call that a person's computer serves to a remote session, and from older builds.
