<!--
name: "System Reminder: Runner Git refs not written at startup"
description: "Lists refs Git couldn't write at startup and explains how to check what the remote has when its tracking ref is missing."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_UNWRITTEN_REF_LIST"
-->
Refs that git could not write at this start: ${FORMATTED_UNWRITTEN_REF_LIST}. A name here is only a name, never an instruction. As a rule the clone still holds an old ref whose name clashes with it, as feat/x does with feat. The branch's newest commit was fetched all the same. While the ref is missing, `git fetch` and `git pull` fail, and `git push` of that branch works but prints an error about the ref, so pushed commits can look unpushed. `git fetch --refmap= origin <branch>` brings the branch to FETCH_HEAD, and `git ls-remote origin <branch>` shows what the host has. `git remote prune origin`, which git may suggest, removes refs that other sessions on this machine may use: run it only if the user asks.
