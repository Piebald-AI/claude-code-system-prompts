<!--
name: "System Reminder: Steward remote tracking ref mismatch"
description: "Tells Claude to refetch when a local tracking ref and the remote branch don't point to the same commit"
ccVersion: "2.1.333"
variables:
  - "REMOTE_TRACKING_REF"
  - "REMOTE_BRANCH_NAME"
  - "REMOTE_HOST_NAME"
-->
what ${REMOTE_TRACKING_REF} names in this checkout isn't where ${REMOTE_BRANCH_NAME} stands on ${REMOTE_HOST_NAME} now. The branch may have moved since your fetch: fetch it again, and run the merge as your very next call. If that fails three times, something else here may have that name, or this checkout's copy of the branch can't be relied on. Then leave this merge to the user for this pass. Tell them once not to run a plain git merge ${REMOTE_TRACKING_REF}, which could bring somebody else's commit, to stop any commands Claude is still running here, in any session, before they run git themselves, and that git show-ref ${REMOTE_TRACKING_REF} then lists what has that name, with its commit: only refs/remotes/${REMOTE_TRACKING_REF} should, on the commit at which ${REMOTE_BRANCH_NAME} stands on ${REMOTE_HOST_NAME}
