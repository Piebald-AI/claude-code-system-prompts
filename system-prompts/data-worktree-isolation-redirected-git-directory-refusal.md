<!--
name: "Data: Worktree isolation redirected git directory refusal"
description: "Error text refusing a registered worktree whose .git points somewhere else, warning against git worktree repair and appending manual registry cleanup guidance"
ccVersion: "2.1.350"
variables:
  - "WORKTREE_PATH"
  - "REGISTERED_HOST_PATH"
  - "FORMATTED_WORKTREE_REGISTRY_ENTRY"
  - "DISPLAY_REDIRECTED_GIT_DIRECTORY"
  - "DISPLAY_REGISTERED_HOST_PATH"
  - "DISPLAY_WORKTREE_REGISTRY_DIRECTORY"
-->
Refusing to use ${WORKTREE_PATH} as an isolation worktree: ${REGISTERED_HOST_PATH} registers it (${FORMATTED_WORKTREE_REGISTRY_ENTRY}), but its .git now leads to ${DISPLAY_REDIRECTED_GIT_DIRECTORY} instead of that entry. Unless you re-pointed it yourself, treat the worktree as tampered with: run no git in it, and do not re-link it with git worktree repair, which points each of that checkout's worktrees, this one included, at whichever entry names it — code running in a worktree can add such an entry. Copy out what you need and delete it. Before any git worktree command in ${DISPLAY_REGISTERED_HOST_PATH}, look through ${DISPLAY_WORKTREE_REGISTRY_DIRECTORY} by hand: git keeps one plain directory there per linked worktree, the one that worktree's .git file names (gitdir: followed by its path). Remove any symbolic link with unlink (never rm with a trailing slash, which follows the link) and delete every entry that is not named by the .git file of a worktree you have, a second entry for the same worktree included — code running in a worktree can plant any of these, git worktree prune follows a planted link and empties the directory it points to, and of two entries naming one worktree it keeps whichever name sorts first. Then run git worktree prune in ${DISPLAY_REGISTERED_HOST_PATH}; if git worktree list there still shows this path, run git worktree unlock on it and prune again, until it is no longer listed. Then recreate the worktree (on a new branch if git says the old one is already used by a worktree elsewhere).
