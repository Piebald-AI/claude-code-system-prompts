<!--
name: "Data: Ship initial push confirmation"
description: "Shows what /ship pushed or found already on GitHub, whether the pull request was opened or updated, and which changed files stayed out of the commit"
ccVersion: "2.1.350"
variables:
  - "SHIP_PUSH_RESULT"
  - "SHIP_PUSH_TARGET"
  - "PULL_REQUEST_NUMBER"
  - "COMMIT_RESULT"
  - "SHIP_COMMAND"
  - "PRE_COMMIT_PERMISSION_RECORD"
  - "DID_COMMIT"
  - "PERMISSION_CONFIRMATION"
-->
${(() => {
  const pushed = SHIP_PUSH_RESULT.onGitHub?.pushed === true;
  const opened = SHIP_PUSH_RESULT.onGitHub?.opened === true;
  const added = pushed && !opened && SHIP_PUSH_TARGET.onto !== undefined;
  const request = `pull request #${PULL_REQUEST_NUMBER}`;
  const heading = `Your pull request${added ? "" : " is open"}: https://${SHIP_PUSH_TARGET.host}/${SHIP_PUSH_TARGET.repo}/pull/${PULL_REQUEST_NUMBER}`;
  const fileCount = COMMIT_RESULT?.files;
  const leftOut = COMMIT_RESULT?.leftOut?.length ?? 0;
  const commits = SHIP_PUSH_TARGET.commits;
  const status = !pushed
    ? `${SHIP_PUSH_TARGET.branch} was already on ${SHIP_PUSH_TARGET.repo}.${opened ? ` ${SHIP_COMMAND} opened the pull request.` : ""}`
    : PRE_COMMIT_PERMISSION_RECORD !== undefined
      ? `${SHIP_COMMAND} ${DID_COMMIT ? `committed your changes${fileCount !== undefined ? ` (${fileCount} ${fileCount === 1 ? "file" : "files"})` : ""} and ` : ""}pushed ${SHIP_PUSH_TARGET.branch} (${commits} ${commits === 1 ? "commit" : "commits"}) to ${SHIP_PUSH_TARGET.repo}${added ? `, onto ${request}` : ""}.`
      : `${SHIP_COMMAND} ${DID_COMMIT ? `committed your changes${added ? "," : " and"} ` : ""}pushed ${SHIP_PUSH_TARGET.branch} to ${SHIP_PUSH_TARGET.repo}${added ? `${DID_COMMIT ? "," : ""} and added it to ${request}` : ""}.`;
  const leftOutNote = leftOut === 0 ? "" : ` ${leftOut} changed ${leftOut === 1 ? "file that can run code or set rules elsewhere isn't" : "files that can run code or set rules elsewhere aren't"} in the commit: git status shows ${leftOut === 1 ? "it" : "them"}. To add ${leftOut === 1 ? "it" : "them"} to the pull request, commit and push ${leftOut === 1 ? "it" : "them"} yourself.`;
  return `${heading}\n${status} ${PERMISSION_CONFIRMATION}${leftOutNote}`;
})()}
