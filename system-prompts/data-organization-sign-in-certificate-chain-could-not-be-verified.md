<!--
name: "Data: Organization sign-in certificate chain could not be verified"
description: "Explains what the user's IT team can check when the sign-in server doesn't provide a certificate chain Claude Code can verify"
ccVersion: "2.1.350"
variables:
  - "CERTIFICATE_ERROR_CODE"
-->
Claude Code could not verify the certificate of your organization's identity provider (${CERTIFICATE_ERROR_CODE}). The certificates that Claude Code received don't lead to an authority that it trusts. Ask your IT administrator which cause applies. A proxy that inspects TLS traffic, or a private authority, may have signed them. If so, set NODE_EXTRA_CA_CERTS to a file that holds that authority's certificate, or add it to the system certificate store. Then start Claude Code again. Or the identity provider may leave out an intermediate certificate, which browsers fetch by themselves. If so, ask whoever runs the identity provider to make it send its full certificate chain. Then try again.
