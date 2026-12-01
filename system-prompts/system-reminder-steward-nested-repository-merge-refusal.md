<!--
name: "System Reminder: Steward nested repository merge refusal"
description: "Explains why the watch won't merge changes into a nested repository or a path it can't check"
ccVersion: "2.1.333"
variables:
  - "MERGE_HANDOFF_NOTE"
  - "DIFF_REVIEW_INSTRUCTIONS"
  - "MERGE_TARGET"
-->
this merge would write in a repository below the top folder (a second work tree, a clone, a submodule or a bare repository), or at a path that can't be checked for one. git and Claude Code obey such a folder's own hooks, settings and .mcp.json, so what this merge writes there could run when someone next works in it. ${MERGE_HANDOFF_NOTE} Tell them once to stop any commands Claude is still running here, in any session, before they run git themselves, then to read ${DIFF_REVIEW_INSTRUCTIONS}, and to look among the paths shown for a folder that is a repository of its own (it holds .git, or is a bare repository). If they find none, a folder on one of those paths is a link, or a name there couldn't be read. They can merge ${MERGE_TARGET} in this checkout and push it themselves. If it is a repository they don't need here, they can move it out (a linked work tree with git worktree move) and ask you to try again. If their merge ends this watch, they run /steward again. Don't try it again until they have done one of these
