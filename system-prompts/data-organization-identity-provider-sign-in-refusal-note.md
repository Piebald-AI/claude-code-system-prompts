<!--
name: "Data: Organization identity provider sign-in refusal note"
description: "Adds recovery instructions when the gateway refuses a sign-in through the organization's identity provider"
ccVersion: "2.1.337"
variables:
  - "ORGANIZATION_GATEWAY_SIGN_IN_MODULE"
  - "IS_VSCODE_HOST_FN"
  - "GATEWAY_IDP_RECOVERY_MODULE"
  - "ACTIVE_HYBRID_CREDENTIAL_HELPER"
-->
 · it did not accept your sign-in through your organization's identity provider${ORGANIZATION_GATEWAY_SIGN_IN_MODULE.organizationGatewayIdpSignIn()===void 0?": Claude Code can't offer that sign-in here, so ask your administrator":IS_VSCODE_HOST_FN()?` · ${GATEWAY_IDP_RECOVERY_MODULE.howToSignInToOrganizationsGateway(ACTIVE_HYBRID_CREDENTIAL_HELPER.provider==="bedrock").slice(0,-1)}`:ACTIVE_HYBRID_CREDENTIAL_HELPER.provider==="bedrock"?" · Run /login in Claude Code. Or run claude auth login --organization-gateway in a terminal, then start Claude Code again":" · Run /login in Claude Code, or claude auth login --organization-gateway in a terminal, to sign in again"}
