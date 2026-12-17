<!--
name: "System Reminder: Artifact auto-replies couldn't resume after sign-out"
description: "Tells the model to keep the Artifact reply stop in place until the user signs in again and still wants it resumed."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_ARTIFACT_URL"
-->
Auto-replies were NOT resumed on ${FORMATTED_ARTIFACT_URL}: this session has no claude.ai login the artifact service accepts (signed out, expired or revoked). The stop stays in place; tell the user to sign in again (in a terminal, /login), and call resume_replies again after that only if they still want auto-replies resumed.
