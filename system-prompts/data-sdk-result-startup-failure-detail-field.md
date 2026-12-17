<!--
name: "Data: SDK result startup_failure_detail field"
description: "Gives SDK hosts a more specific startup failure cause alongside the main reason, without parsing error text."
ccVersion: "2.1.350"
-->
@internal The more specific cause beside startup_failure_reason, so a host can name it without parsing the text in errors. ip_not_in_allowed_range, beside org_config_refused: the machine running Claude Code connects from an IP address outside the organization's allowed range, so a new sign-in does not help. certificate_unverified, beside org_config_required_unavailable: the TLS certificate presented for api.anthropic.com could not be verified, most often because a proxy re-signs traffic and the machine does not trust its CA; an expired certificate, a wrong name or a wrong clock reads the same. Absent for every other cause and from older producers.
