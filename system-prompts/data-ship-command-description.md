<!--
name: "Data: Ship command description"
description: "Describes the host-aware and GitHub versions of the registered /ship command."
ccVersion: "2.1.350"
variables:
  - "HAS_REPO_HOST_HELPER"
-->
${HAS_REPO_HOST_HELPER ? "Works on this repo's host, not just GitHub: commit, push, open a merge or pull request, review, fix and watch up to 7 days. It helps you sign in (ssh isn't enough). Claude is told never to merge it." : "On GitHub, commit and push your work, and open a pull request if there is none. Review the change. If it is pushed, on any git host, fix the real problems and watch it until it is merged or closed, for up to 7 days. Claude is told never to merge it."}
