<!--
name: "System Reminder: CodeHost thread resolution refused"
description: "Explains a definite host refusal, tells Claude to leave the thread open, and says when to stop resolving threads for the pass."
ccVersion: "2.1.350"
variables:
  - "IS_BITBUCKET_HTTP_403"
  - "IS_BITBUCKET_SERVER_HTTP_409"
  - "HOST_FAILURE_REASON"
  - "SHOW_CREDENTIAL_GUIDANCE"
  - "TOKEN_INSTRUCTIONS"
  - "HOST_IS_GITLAB"
  - "STOP_RESOLVING_THIS_PASS"
-->
Claude Code didn't resolve this: ${IS_BITBUCKET_HTTP_403 ? "the host refused, as it may for a thread that isn't on the diff or whose first comment is deleted. Tell the user that once, leave the thread open, and go on with your other threads" : `${IS_BITBUCKET_SERVER_HTTP_409 ? "the host reported a conflict, and Claude Code can't tell why." : `the call to the host didn't go through (${HOST_FAILURE_REASON}).${SHOW_CREDENTIAL_GUIDANCE ? ` The call takes ${TOKEN_INSTRUCTIONS}${HOST_IS_GITLAB ? ", or a fine-grained token with Merge Request: Update" : ""}. It also takes a role on the project that may resolve threads on the ${HOST_IS_GITLAB ? "merge request" : "pull request"}, and a thread that can be resolved. Tell the user that once.` : ""}`} Leave the thread open${STOP_RESOLVING_THIS_PASS ? ", and resolve no more threads in this pass" : ""}`}.
