<!--
name: "Data: Sandbox credentials.sigv4 setting"
description: "Describes the proxy policy for AWS request shapes it can't re-sign with masked credentials."
ccVersion: "2.1.350"
-->
Policies for AWS SigV4 request shapes the proxy cannot re-sign (streaming, presigned, sigv4a) when they reference a masked credential pair: `deny` (default) or `passthrough`. Only honored from user, managed/policy, or CLI (`--settings`) settings — project settings (.claude/settings.json and .claude/settings.local.json) are ignored.
