<!--
name: "System Reminder: Artifact watch ended after sign-in refusal"
description: "Explains why a session stopped watching an Artifact and how signing in again can restore the watch."
ccVersion: "2.1.350"
variables:
  - "ESCAPED_ARTIFACT_URL"
-->
<event>Watch on ${ESCAPED_ARTIFACT_URL} ended — this session has no claude.ai login the artifact service accepts (signed out, expired or revoked). This session no longer keeps track of new versions of it; let the user know this session's claude.ai sign-in was refused, so it no longer hears this artifact's comments or republishes; once they sign in again (in a terminal, they run /login), a publish of it or an explicit watch brings it back; start a watch only if the user asks or your current task still needs it.</event>
