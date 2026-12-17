<!--
name: "Data: Sandbox credentials.allowPlaintextInject setting"
description: "Describes the default-off test setting and warns why ordinary HTTP can't verify the other end or encrypt credentials."
ccVersion: "2.1.350"
-->
Allow sentinel→real substitution on the plain-HTTP proxy path. Defaults to false: without TLS termination the upstream identity is unverified and the credential travels in cleartext. Set only for trusted-network test fixtures. Only honored from user, managed/policy, or CLI (`--settings`) settings — project settings (.claude/settings.json and .claude/settings.local.json) are ignored.
