<!--
name: "System Reminder: Steward merge permission handoff"
description: "Leaves the merge to the user when a branch-level ask rule wouldn't match a merge command naming a commit"
ccVersion: "2.1.334"
variables:
  - "REMOTE_TRACKING_REF"
  - "BASH_TOOL_NAME"
-->
this session's rules ask before a merge of ${REMOTE_TRACKING_REF}, or couldn't be read, and a watch's merge names a commit, which such a rule doesn't match, so nothing would ask, and this merge is the user's. Tell them once that they have two ways. They can merge ${REMOTE_TRACKING_REF} in this checkout and push it themselves: if that ends this watch, they run /steward again. Or, outside don't ask mode, they can add the ask rule ${BASH_TOOL_NAME}(git * merge *) to their user settings in /permissions and run /steward again, so that the watch's merge asks too (a change to this project's settings would end the watch). Don't try it again in this pass, nor later until they have done one of these
