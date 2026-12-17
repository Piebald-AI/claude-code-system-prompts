<!--
name: "Agent Prompt: /code-review GitLab comment posting"
description: "Directs code review findings to a general GitLab merge request note when the comment flag is enabled"
ccVersion: "2.1.350"
variables:
  - "GITLAB_MR_IID"
  - "GITLAB_REPOSITORY_REFERENCE"
-->


## Posting to GitLab (--comment)

The `--comment` flag was passed. After producing the findings list, if the
review target is a GitLab merge request, post the findings as one general MR
note via `glab mr note${GITLAB_MR_IID?` ${GITLAB_MR_IID}`:""}${GITLAB_REPOSITORY_REFERENCE?` -R ${GITLAB_REPOSITORY_REFERENCE}`:""} -m "<body>"`${GITLAB_REPOSITORY_REFERENCE?"":` from inside that project's checkout`}
(every finding with its file:line, the issue, and the suggested fix). Open each finding's text with its severity in words, never with an emoji:
"Important:", "Pre-existing (not from this change, not blocking):" or "Nit (optional):". glab has no single verb for line-anchored
comments; those require `glab api projects/:id/merge_requests/:iid/discussions`,
so post the general note unless the user asks for inline threads. If glab is
not available in this session, print the findings instead. If the target is
not an MR, print the findings to the terminal and note that `--comment` was
ignored.
