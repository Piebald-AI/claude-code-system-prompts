<!--
name: "Data: SDK oauth_token_refresh refused_bearer_sha256 field"
description: "Defines the refused-bearer digests a host can use to decide whether to renew a credential."
ccVersion: "2.1.350"
-->
Sent with an ask that has a kind and with no other, empty when no bearer was refused: lowercase-hex SHA-256 digests of the bearers of that kind that servers refused under the current sign-in token, the newest 16 at most, the latest refusal last. A host that reads them forces a renewal only when the bearer it would hand over is among them. Absent: a CLI that predates the field, or one whose outbound frames are stored server-side.
