<!--
name: "Data: inferenceIdpOidc setting"
description: "Documents the managed gateway sign-in provider setting, its accepted fields, and where it's read."
ccVersion: "2.1.350"
-->
The identity provider that people sign in to, with /login or claude auth login, for the gateway that ANTHROPIC_BASE_URL names in the same managed settings' env. The provider's token is then the only credential that Claude Code sends there, in place of an API key, auth token, apiKeyHelper or claude.ai login. Takes the value of Claude Desktop's inferenceIdpOidc: an object with clientId, and issuer (or authorizationUrl and tokenUrl), and optional scopes, bearerTokenType ("id_token", the default, or "access_token"), appendOfflineAccess, resource, redirectHost and redirectPort. The provider must allow http://127.0.0.1:<port>/gateway-sign-in/callback, which is not Claude Desktop's address. The port changes at each sign-in unless redirectPort sets it. Honored only from MDM or managed-settings.json; ignored in user, project and remote-delivered settings, and in a policy helper's output.
