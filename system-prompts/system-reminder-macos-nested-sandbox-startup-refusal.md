<!--
name: "System Reminder: macOS nested sandbox startup refusal"
description: "Explains why commands can't start inside a second macOS sandbox and leaves settings changes to the user"
ccVersion: "2.1.333"
variables:
  - "SANDBOX_STARTUP_ERROR_PREFIX"
-->
${SANDBOX_STARTUP_ERROR_PREFIX} macOS refused to start Claude Code's sandbox, most likely because Claude Code already runs inside another macOS sandbox, such as one from an organization's launcher. Sandboxed commands will keep failing until this is fixed, so tell the user. If either sandbox comes from the user's organization, their administrator may have to decide which one stays. If neither does, the user can start Claude Code outside the other sandbox, or review Claude Code's own with /sandbox. Changing the sandbox's settings is their step, not Claude's.
