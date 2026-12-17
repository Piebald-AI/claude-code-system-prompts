<!--
name: "System Reminder: Artifact live version blocked by the self-hosted runner network"
description: "Explains which outbound connection a self-hosted runner needs to read the live Artifact before publishing."
ccVersion: "2.1.350"
variables:
  - "ARTIFACT_CONTENT_HOST_WILDCARD"
-->
The artifact content host is blocked from this session, so the live version can be neither read nor handed over here. To allow artifact reads here, the network your self-hosted runner is on must allow outbound HTTPS to ${ARTIFACT_CONTENT_HOST_WILDCARD}: the runner's operator can add it where that network is filtered (a firewall, or the proxy that the runner uses). Tell the user, and publish again only once you can build on the live version.
