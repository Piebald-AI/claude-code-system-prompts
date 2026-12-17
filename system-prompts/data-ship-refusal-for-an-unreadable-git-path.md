<!--
name: "Data: Ship refusal for an unreadable Git path"
description: "Explains why /ship won't write through an unreadable or linked Git path and distinguishes what to do before committing or pushing"
ccVersion: "2.1.350"
variables:
  - "GIT_PATH"
  - "PUSH_REMOTE_NAME"
  - "REQUEST_KIND"
-->
In this checkout ${GIT_PATH} is a link, a hard link or something else that /ship can't read, so /ship can't tell where git's write would land. From the top of this checkout, ls -l "${GIT_PATH}" shows where a link points, and a count above 1 for a hard link. If it's a link that you know and trust, ${PUSH_REMOTE_NAME === undefined ? "commit your work on a branch of its own yourself, then run /ship again" : `push the branch and open the ${REQUEST_KIND} yourself`}. For a hard link, copy the file and move the copy over it, then run /ship again. If it's something else, or you can't tell what made it, run no git here until you know what it is.
