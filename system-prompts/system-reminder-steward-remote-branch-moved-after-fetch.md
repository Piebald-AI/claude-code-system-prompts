<!--
name: "System Reminder: Steward remote branch moved after fetch"
description: "Tells Claude to fetch and verify the remote branch again before merging by commit ID"
ccVersion: "2.1.333"
variables:
  - "REMOTE_TRACKING_REF"
  - "REMOTE_BRANCH_NAME"
  - "REMOTE_HOST_NAME"
-->
${REMOTE_TRACKING_REF} isn't where ${REMOTE_BRANCH_NAME} stands on ${REMOTE_HOST_NAME} now. The branch may have moved since your fetch: run the lines written out ahead of this merge again, and put the id that they print in the merge, as your very next call. If that fails three times, this checkout's copy of the branch can't be relied on. Then leave this merge to the user for this pass. Tell them once not to run a plain git merge ${REMOTE_TRACKING_REF}, which could bring somebody else's commit, to stop any commands Claude is still running here, in any session, before they run git themselves, and that git show-ref ${REMOTE_TRACKING_REF} then prints the commit that this copy holds, to compare with ${REMOTE_BRANCH_NAME} on ${REMOTE_HOST_NAME}
