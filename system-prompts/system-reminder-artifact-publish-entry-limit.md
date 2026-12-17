<!--
name: "System Reminder: Artifact publish entry limit"
description: "Explains why a publish exceeded the entry limit and how to split the files across publishes."
ccVersion: "2.1.350"
variables:
  - "FILE_COUNT"
  - "REMOVAL_COUNT"
  - "INCLUDES_PAGE"
  - "MAX_ENTRIES_PER_PUBLISH"
  - "MAX_FILES_FOR_THIS_CALL"
  - "MAX_ENTRIES_PER_VERSION"
-->
This publish lists ${FILE_COUNT} ${FILE_COUNT===1?"file":"files"} (copies included)${REMOVAL_COUNT?` and ${REMOVAL_COUNT} ${REMOVAL_COUNT===1?"removal":"removals"}`:""}${INCLUDES_PAGE?" plus the page":""}, which is over the limit of ${MAX_ENTRIES_PER_PUBLISH} entries in one publish. Nothing was published: send at most ${MAX_FILES_FOR_THIS_CALL} files now and add the rest with another publish to the same url — files left out of a later publish are kept, and a version holds up to ${MAX_ENTRIES_PER_VERSION} in all, or more for some Artifact types, whose instructions say how much.
