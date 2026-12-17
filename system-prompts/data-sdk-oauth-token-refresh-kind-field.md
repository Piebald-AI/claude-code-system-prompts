<!--
name: "Data: SDK oauth_token_refresh kind field"
description: "Defines which type of credential the SDK host is being asked to supply."
ccVersion: "2.1.350"
-->
Which host-handed bearer the CLI asks for. Absent: the claude.ai sign-in token (the only meaning hosts that predate the field know). 'sessions': the second token that authorizes the cloud-sessions API, which a host that set CLAUDE_CODE_SDK_HAS_SESSIONS_OAUTH_REFRESH answers; it must belong to the same account and organization as the sign-in token. 'sessions_quiet': the same token, asked only of a host that also set CLAUDE_CODE_SDK_HAS_QUIET_SESSIONS_ASK, which shows the person nothing for it, then or later, and answers null where it cannot be had so. 'gateway': the sign-in for the gateway that the host set, asked only where its Authorization line in ANTHROPIC_CUSTOM_HEADERS is the placeholder for it.
