<!--
name: "System Reminder: Steward merge permission handoff"
description: "Leaves the merge to the user when a branch-level ask rule wouldn't match a merge command naming a commit"
ccVersion: "2.1.333"
variables:
  - "REMOTE_TRACKING_REF"
  - "BASH_TOOL_NAME"
-->
this session's rules ask before a merge of ${REMOTE_TRACKING_REF}, or couldn't be read, and a watch's merge names a commit, which such a rule doesn't match, so nothing would ask, and this merge is the user's. Tell them once that they can merge ${REMOTE_TRACKING_REF} in this checkout and push it themselves, or add the ask rule ${BASH_TOOL_NAME}(git * merge *) to their user settings in /permissions so that the watch's merge asks too (a change to this project's settings would end the watch), and that if their merge ends this watch, they run /steward again. Don't try it again in this pass, nor later until they have done one of these
