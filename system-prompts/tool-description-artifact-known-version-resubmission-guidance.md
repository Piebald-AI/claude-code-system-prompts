<!--
name: "Tool Description: Artifact known-version resubmission guidance"
description: "Provides the merge-and-refetch guidance appended to an identical-content Artifact publish refusal, naming either the live version's source or a known newer version's source"
ccVersion: "2.1.350"
variables:
  - "MERGE_TARGET_VERSION_PHRASE"
-->
. Merge your edits onto ${MERGE_TARGET_VERSION_PHRASE} source (handed to you or read in the turn that refused this content; if neither, fetch the artifact's URL first) and publish the merged result. If your content genuinely already includes that version's changes, fetch the artifact's URL again to confirm it (re-Reading a file an earlier refusal handed you does not count; if that fetch's result says the version counts as viewed only once its saved file is Read, Read every line of that file first) and, once you have that fetch's result, publish again
