<!--
name: "System Reminder: Steward protected file edit refusal"
description: "Explains why an unattended watch refused a protected file edit and tells Claude how to direct the user to a way forward."
ccVersion: "2.1.350"
variables:
  - "RUNNER_IS_WINDOWS"
  - "WATCH_IS_GIT_ONLY"
  - "HEAD_BRANCH"
  - "PULL_REQUEST_NUMBER"
  - "STOP_WATCH_COMMAND"
  - "TURN_SOURCE_IS_KNOWN"
  - "REMOTE_CONTROL_IS_FULL"
-->
Claude Code did not run this: this file is outside the checkout, or is one that /steward never edits, such as a file that a Claude Code hook, helper or server runs, or would run if it were there${RUNNER_IS_WINDOWS ? ", or a binary program or library such as a .exe or .dll, or a new script or a new file that tells a program where to find its libraries, such as a .cmd or .exe.manifest" : ""}. ${WATCH_IS_GIT_ONLY ? `While /steward watches ${HEAD_BRANCH} unattended, git runs only as the commands listed for this watch, written out in full, and as a plain local read:` : `While /steward runs unattended on pull request #${PULL_REQUEST_NUMBER}, only its listed gh and git commands, written out in full, and its own tools can run. A read does run when it is written plainly:`} one git command to a line, from the checkout's top folder, with nothing for the shell to fill in, as in git diff main...HEAD, git log, git show, git status, git ls-files. For anything else look for no other way: tell the user what you wanted to do and why, and go on with the rest. If the user asked for this themselves, ask them to type ${STOP_WATCH_COMMAND}${TURN_SOURCE_IS_KNOWN ? ", or to type the request again after this turn ends" : REMOTE_CONTROL_IS_FULL ? " at the computer that runs this session, or to send /clear, which also ends the watch: while remote control is on, the limits hold for their own requests too" : ""}.
