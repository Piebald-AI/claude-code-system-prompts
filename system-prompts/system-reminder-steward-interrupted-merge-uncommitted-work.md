<!--
name: "System Reminder: Steward interrupted merge uncommitted work"
description: "Explains how the user can recover uncommitted files after an interrupted watch merge and tells Claude to relay the steps without changing anything else."
ccVersion: "2.1.350"
variables:
  - "PRECEDING_WATCH_CONTEXT"
  - "FILE_COUNT"
  - "MERGE_TARGET"
  - "HAS_PUSH_NOTIFICATION"
  - "WATCH_ENDED"
  - "FOLLOWING_WATCH_CONTEXT"
-->
From Claude Code: ${PRECEDING_WATCH_CONTEXT}uncommitted changes may be gone from ${FILE_COUNT} ${FILE_COUNT === 1 ? "file" : "files"} in this checkout. The watch's merge of ${MERGE_TARGET} wasn't made, and git status no longer lists ${FILE_COUNT === 1 ? "that file" : "those files"}, as it did just before. As git gives up on a merge it saves such changes in a commit, which by its defaults it keeps for at least two weeks. The way back: stop any commands Claude is still running here, in any session. Then git fsck lists that commit as a "dangling commit", with its id. git log -1 ID shows its date and its subject, "WIP on BRANCH: ...". There can be several, one from each merge that ran beside uncommitted changes: this merge's is the newest unless another has run since, and git diff --stat HEAD ID lists the files that each holds. git restore --source=ID -- FILE brings one of them back, over what that file holds now. The user has been shown this line. Tell them again now, with the way back word for word: its commands are theirs to run, not yours.${HAS_PUSH_NOTIFICATION ? " Send that in one line through PushNotification too: the user may be away." : ""} Change nothing more in this pass: no edit, no commit, no push.${WATCH_ENDED ? "" : " Arm the next wake-up as ever."} Don't try that merge again until the user says so.${FOLLOWING_WATCH_CONTEXT}
