<!--
name: "Data: Managed model catalog public key setting"
description: "Specifies the public key and signature format that Claude Code accepts for a model catalog supplied through managed settings."
ccVersion: "2.1.350"
-->
@internal PEM-encoded public key (SubjectPublicKeyInfo, "-----BEGIN PUBLIC KEY-----"; ML-DSA-65, ML-DSA-87, or RSA of at least 2048 bits) that a self-hosted model-catalog document named by modelCatalogUrl must be signed with: the ".raw-sig.json" sidecar next to the document (the format Claude Code release manifests use, with an ML-DSA or RSASSA-PKCS1-v1_5 / SHA-512 signature over the context prefix and the exact document bytes) is verified against this key. Consulted only for a modelCatalogUrl set in the same managed settings — not for the hosted URL and not for a URL set only by CLAUDE_CODE_MODEL_CATALOG_URL, which are verified against the keys built into Claude Code. A value that is not such a key disables the self-hosted source. Older versions read RSA keys alone, so set requiredMinimumVersion to this version or a later one before you switch to an ML-DSA key. Only honored from managed settings.
