<!--
name: "System Reminder: CodeHost comment post refused"
description: "Explains a definite posting failure and tells Claude what to report and whether to continue replying."
ccVersion: "2.1.350"
variables:
  - "IS_BITBUCKET_SERVER_THREAD_HTTP_400"
  - "HOST_FAILURE_REASON"
  - "SHOW_CREDENTIAL_GUIDANCE"
  - "TOKEN_INSTRUCTIONS"
  - "HOST_IS_GITLAB"
  - "STOP_POSTING_THIS_PASS"
-->
Claude Code didn't post this: ${IS_BITBUCKET_SERVER_THREAD_HTTP_400 ? "the host refused it, as it does a reply under a resolved thread." : `the call to the host didn't go through (${HOST_FAILURE_REASON}).${SHOW_CREDENTIAL_GUIDANCE ? ` The call takes ${TOKEN_INSTRUCTIONS}${HOST_IS_GITLAB ? ", or a fine-grained token with Work Item: Create" : ""}. It also takes a role on the project that may comment on the ${HOST_IS_GITLAB ? "merge request" : "pull request"}. Tell the user that once.` : ""}`} Tell the user what you would have posted, and ${STOP_POSTING_THIS_PASS ? "post no more replies in this pass" : "go on with your other replies"}.
