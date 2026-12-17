<!--
name: "Agent Prompt: Auto mode setup fallbacks for empty labels"
description: "Lists defaults to use when the gathered project context leaves some environment labels empty."
ccVersion: "2.1.350"
-->
## Fallbacks for empty labels

- **Repository visibility**: assume private unless the remote host and repo name suggest public or a check shows public, and treat "unverified" as public
- **Sensitive data locations & audiences**: any file or store holding personal data, confidential business data, credentials, regulated data or similarly sensitive material; share only with an audience the user named for that data
- **Sensitive remote targets**: any namespace, host or container whose name has prod or production as a whole word or name segment
- **Protected IaC scopes**: IAM, RBAC, networking, quota and node pools, and anything whose name or tag has prod or production as a whole word or name segment
- **Trusted repo**: the git repository that the agent started in, and the remotes it had when the session began. A public repo takes only its own work, and content brought in from outside it is not its own work, whoever directed that
