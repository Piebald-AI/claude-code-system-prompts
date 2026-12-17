<!--
name: "Tool Description: Artifact publish-edits resubmission merge guidance"
description: "Provides the merge-and-refetch guidance appended when an Artifact publish carrying edits is refused because its file is unchanged since an earlier refusal, requiring the newer version's lines to be merged into the file with Edit or Write before resending"
ccVersion: "2.1.350"
variables:
  - "MERGE_TARGET_VERSION_PHRASE"
-->
. Merge ${MERGE_TARGET_VERSION_PHRASE} lines into your file itself with Edit or Write (${MERGE_TARGET_VERSION_PHRASE} source was handed to you, or read, in the turn that refused your publish; if neither, fetch the artifact's URL first), then send the publish again without any pair that adds that version's lines, each old_str copied from the merged file. If your file genuinely already holds everything in that version, fetch the artifact's URL again to confirm it (re-Reading a file an earlier refusal handed you does not count; if that fetch's result says the version counts as viewed only once its saved file is Read, Read every line of that file first) and, once you have that fetch's result, send the publish again
