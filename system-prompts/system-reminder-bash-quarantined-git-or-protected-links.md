<!--
name: "System Reminder: Bash quarantined Git or protected links"
description: "Warns in Bash output that entries were moved out of Git's reach or that links to protected files were moved aside, and explains what to check before committing."
ccVersion: "2.1.350"
-->
Claude Code renamed one or more entries in a .git folder, or links to settings or other protected files, so that nothing outside the sandbox follows them. Each now has a name like .<name>.claude-sandbox-quarantine-<hex> in the same folder. Past 100 in one folder, links at index.stash.<pid>, fast_import_crash_<pid> or NOTES_MERGE_WORKTREE are deleted, not renamed; that may not have happened here. If one was a settings file, ignore list, attributes file or hook, it no longer applies. If one was a branch or HEAD, that branch may be missing or at an older commit, and git may report no repository or use one in a folder above. Check before committing. Do not rename them back: tell the user.
