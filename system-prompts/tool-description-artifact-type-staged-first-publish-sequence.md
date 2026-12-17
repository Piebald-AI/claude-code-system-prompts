<!--
name: "Tool Description: Artifact type staged first-publish sequence"
description: "Explains the staged multi-call publish sequence for an Artifact type whose first publish needs an index file plus an initial content file published immediately, followed by the remaining files in later calls"
ccVersion: "2.1.350"
variables:
  - "ARTIFACT_TYPE_INDEX_FILENAME"
  - "FIRST_PUBLISH_INDEX_CONTENT"
  - "FIRST_PUBLISH_FILES_TO_WRITE"
  - "FIRST_PUBLISH_FILES_READY_TO_SEND"
  - "ARTIFACT_URL_JSON"
  - "FIRST_PUBLISH_FILES_TO_SEND"
  - "REMAINING_FILES_TO_WRITE"
  - "INDEX_ONLY_PUBLISH_CASE"
-->
Write the files at those relative paths under one folder in your scratchpad directory (or the working directory), each written directly with your file-writing tool (it creates the folders: no shell step first, never a script that generates the files), in this order: `${ARTIFACT_TYPE_INDEX_FILENAME}` FIRST, complete, ${FIRST_PUBLISH_INDEX_CONTENT} (and its `designSystems` record where a design system is used), then ${FIRST_PUBLISH_FILES_TO_WRITE}, and publish ${FIRST_PUBLISH_FILES_READY_TO_SEND} right away, in one call: `url`: ${ARTIFACT_URL_JSON}, `root`: that folder, `file_path`: the absolute path of `${ARTIFACT_TYPE_INDEX_FILENAME}` in it, `files`: ${FIRST_PUBLISH_FILES_TO_SEND}, plus any design-system files. Then, without pausing for the user, write ${REMAINING_FILES_TO_WRITE} and publish them with the same `url` and `root` — all in one more call, or a few files per call as you go (`file_path`: one new file's absolute path, `files`: the other new ones) — each call carrying only files no earlier call sent (each publish keeps the files earlier calls sent); ${INDEX_ONLY_PUBLISH_CASE} is done after the first call.
