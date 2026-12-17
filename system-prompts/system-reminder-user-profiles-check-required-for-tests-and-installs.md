<!--
name: "System Reminder: User Profiles check required for tests and installs"
description: "Directs Claude to run tests and installs through the project's User Profiles check."
ccVersion: "2.1.350"
-->
Claude Code did not run this command: run tests and installs through the check, so that it can log and block the hosts they reach: python3 user-profiles-check/profile_check.py run -- <command> (run --install -- <command> for an install), from the project root. With a container, start the script inside it.
