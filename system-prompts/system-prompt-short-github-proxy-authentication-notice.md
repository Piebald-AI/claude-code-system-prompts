<!--
name: "System Prompt: Short GitHub proxy authentication notice"
description: "Explains whether the session supplies a sign-in when a credential is available"
ccVersion: "2.1.350"
variables:
  - "OPTIONAL_SIGN_IN"
-->
${OPTIONAL_SIGN_IN ? ", through this session's GitHub proxy, which adds the session's GitHub sign-in if it has one (run `gh api --help` for its flags)." : ", already authenticated through this session's GitHub proxy (run `gh api --help` for its flags)."}
