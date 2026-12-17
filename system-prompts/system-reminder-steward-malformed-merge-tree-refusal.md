<!--
name: "System Reminder: Steward malformed merge tree refusal"
description: "Leaves the merge to the user when a checked tree lists files in a way Git wouldn't normally write, and tells Claude when it can try again."
ccVersion: "2.1.350"
variables:
  - "MERGE_TARGET"
  - "STEWARD_RESTART_COMMAND"
-->
${MERGE_TARGET}, or the commit checked out here, lists its files in a way that git itself never writes, such as one folder twice, so this merge could put files on the disk that nothing has checked. Leave this merge to the user. Tell them once that it may hide files, that git fsck and git diff HEAD ${MERGE_TARGET} show them, to merge it only if they trust whoever pushed it, and that if their merge ends this watch, they run ${STEWARD_RESTART_COMMAND} again. Go on with the rest, and don't try it again until the branch has moved on
