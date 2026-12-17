<!--
name: "Data: SDK warning model_switch field"
description: "Names the model that refused and the fallback model in a Remote Control warning about a safeguard-triggered switch."
ccVersion: "2.1.350"
-->
@internal Present on the warning that tells Remote Control viewers that a safeguard switched the model, so a host can draw its own card instead of showing `content`. original_model: the model that refused. fallback_model: the one that the session now uses. Absent unless both hold model-id characters only. Untrusted: render as plain text.
