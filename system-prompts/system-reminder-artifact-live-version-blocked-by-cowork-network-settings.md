<!--
name: "System Reminder: Artifact live version blocked by Cowork network settings"
description: "Explains the Cowork network setting that prevents reading an Artifact before publishing on top of it."
ccVersion: "2.1.350"
variables:
  - "ARTIFACT_CONTENT_HOST_WILDCARD"
-->
The artifact content host is blocked from this session, so the live version can be neither read nor handed over here. This cloud session's network access follows the "Allow network egress" setting for Cowork in claude.ai, not an environment allowlist. To allow direct artifact reads here, an organization admin (or the user, on a paid individual plan) can turn that setting on and either allow all domains or add ${ARTIFACT_CONTENT_HOST_WILDCARD} to its additional allowed domains. On the Free plan, only package managers can be allowed. Tell the user, and publish again only once you can build on the live version.
