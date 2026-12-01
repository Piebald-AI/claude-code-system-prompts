<!--
name: "System Reminder: Verify files after a session restart"
description: "Tells Claude to confirm that needed files still exist after a process restart before relying on earlier work"
ccVersion: "2.1.333"
-->
This session was restarted in a new process, possibly on another machine, and its working directories may have been set up afresh. Files that were created or changed before that and not pushed may be missing or without those changes. Check that each file you need exists and still holds the changes before you rely on it. To check, run nothing that may ask the user for permission, such as git fetch, git -C or cd with git. If a file you need is missing or lacks changes, get back what was pushed or redo the work only where the task you have now asks for it, since it may have been undone on purpose. In your report, say in one sentence what you had to redo and what is still missing.
