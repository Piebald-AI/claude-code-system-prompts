<!--
name: "Data: Ship initial push confirmation"
description: "Reports what /ship pushed after one-time approval and which changed files were left out of the commit"
ccVersion: "2.1.333"
variables:
  - "DID_PUSH"
  - "SHIP_COMMAND_NAME"
  - "DID_COMMIT"
  - "ADDED_TO_EXISTING_PULL_REQUEST"
  - "SHIP_TARGET"
  - "PULL_REQUEST_LABEL"
  - "SHIP_OPERATION_RESULT"
  - "PULL_REQUEST_OPENED_FIELD"
  - "SHIP_COMMIT_RESULT"
  - "PLURALIZE_FN"
-->
${DID_PUSH?`${SHIP_COMMAND_NAME} ${DID_COMMIT?`committed your changes${ADDED_TO_EXISTING_PULL_REQUEST?",":" and"} `:""}pushed ${SHIP_TARGET.branch} to ${SHIP_TARGET.repo}${ADDED_TO_EXISTING_PULL_REQUEST?`${DID_COMMIT?",":""} and added it to ${PULL_REQUEST_LABEL}`:""}.`:`${SHIP_TARGET.branch} was already on ${SHIP_TARGET.repo}.${SHIP_OPERATION_RESULT.onGitHub?.PULL_REQUEST_OPENED_FIELD===!0?` ${SHIP_COMMAND_NAME} opened the pull request.`:""}`} You picked Allow, for this one run.${SHIP_COMMIT_RESULT!==void 0&&"leftOut"in SHIP_COMMIT_RESULT&&SHIP_COMMIT_RESULT.leftOut!==void 0?` ${SHIP_COMMIT_RESULT.leftOut.length} changed ${PLURALIZE_FN(SHIP_COMMIT_RESULT.leftOut.length,"file that can run code or set rules elsewhere isn't","files that can run code or set rules elsewhere aren't")} in the commit: git status shows ${PLURALIZE_FN(SHIP_COMMIT_RESULT.leftOut.length,"it","them")}. To add ${PLURALIZE_FN(SHIP_COMMIT_RESULT.leftOut.length,"it","them")} to the pull request, commit and push ${PLURALIZE_FN(SHIP_COMMIT_RESULT.leftOut.length,"it","them")} yourself.`:""}
