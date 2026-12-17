<!--
name: "System Reminder: Steward Windows executable merge refusal"
description: "Asks the user to inspect and merge changes that would introduce, replace, or remove an executable the watch might otherwise run by name on Windows."
ccVersion: "2.1.350"
variables:
  - "BASE_REF"
-->
this merge brings, changes or removes a file that Windows would start as gh, git, or a program that git starts by name (such as git.exe or ssh.exe). A hook's program could start it from this checkout in place of the real one. Leave this merge to the user: tell them so once, and to look at that file before they merge (git diff --name-only HEAD...${BASE_REF} lists it), go on with the rest, and don't try it again in this watch
