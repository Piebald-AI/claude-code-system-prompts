<!--
name: "Data: Organization identity-provider sign-in refusal note"
description: "Explains a gateway refusal after an organization identity-provider sign-in and supplies the available recovery direction and API error detail."
ccVersion: "2.1.350"
variables:
  - "HTTP_STATUS"
  - "IDENTITY_PROVIDER_RECOVERY_NOTE"
  - "NORMALIZED_API_ERROR"
-->
Your organization's gateway ${HTTP_STATUS === 401 ? "didn't accept your sign-in" : "refused the request"}${IDENTITY_PROVIDER_RECOVERY_NOTE}${HTTP_STATUS === 403 ? " · if your sign-in is current, ask your admin about your access" : ""} · API Error: ${NORMALIZED_API_ERROR}
