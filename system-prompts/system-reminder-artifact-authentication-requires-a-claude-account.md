<!--
name: "System Reminder: Artifact authentication requires a Claude account"
description: "Explains which login option gives Artifact tools a claude.ai login and why retrying before sign-in won't help."
ccVersion: "2.1.350"
-->
Artifacts need a claude.ai login. Run /login and select "Claude account with subscription", then retry — the "Anthropic Console account" option does not provide claude.ai credentials.

Every Artifact call is refused like this until a claude.ai login is available, so do not retry; tell the user what is needed.
