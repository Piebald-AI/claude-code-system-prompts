<!--
name: "Data: SDK User Message text_authors Field"
description: "Provenance for parts of a user message, from the named field on the SDK user-message schema."
ccVersion: "2.1.350"
-->
@internal Who wrote which part of this message, for auto mode's server check. Each entry names the UTF-8 bytes of content block `block` (default 0) from `from` up to `to`; `sum` is the first 16 hex characters of their SHA-256. Claude reads the same text either way.
