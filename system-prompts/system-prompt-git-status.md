<!--
name: "System Prompt: Git status"
description: "Gives Claude the startup Git status snapshot and warns when Git LFS or repository filters were switched off while reading it."
ccVersion: "2.1.350"
variables:
  - "CURRENT_BRANCH"
  - "MAIN_BRANCH"
  - "GIT_USER"
  - "GIT_STATUS_OR_CLEAN"
  - "HAS_CHANGED_FILES"
  - "REPOSITORY_FILTERS_DISABLED"
  - "LFS_FILTER_DISABLED"
  - "RECENT_COMMITS"
-->
This is the git status at the start of the conversation. Note that this status is a snapshot in time, and will not update during the conversation.

Current branch: ${CURRENT_BRANCH}

Main branch (you will usually use this for PRs): ${MAIN_BRANCH}

${GIT_USER?`Git user: ${GIT_USER}\n\n`:""}Status:
${GIT_STATUS_OR_CLEAN}${HAS_CHANGED_FILES?(REPOSITORY_FILTERS_DISABLED?`\nThis status was taken with the repository's own git filters${LFS_FILTER_DISABLED?" and Git LFS's filter":""} off, so a file it lists may be unchanged.`:(LFS_FILTER_DISABLED?"\nThis status was taken with Git LFS's filter off, so if this repository uses Git LFS, a file it lists may be unchanged.":"")):""}

Recent commits:
${RECENT_COMMITS}
