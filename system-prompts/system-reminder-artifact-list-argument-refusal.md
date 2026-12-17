<!--
name: "System Reminder: Artifact list argument refusal"
description: "Identifies the allowed list arguments and tells Claude to omit action when it means to publish or update."
ccVersion: "2.1.350"
variables:
  - "LIST_SEARCH_OR_PAGE_TOKEN_ARGUMENT"
  - "ARTIFACT_TYPE_CATALOG_ENABLED"
  - "UNSUPPORTED_ARGUMENTS"
-->
action "list" takes only `limit`, `scope` and ${LIST_SEARCH_OR_PAGE_TOKEN_ARGUMENT}${ARTIFACT_TYPE_CATALOG_ENABLED?" (or `type` or `type_url`, to list the Artifacts made from a type)":""} — remove ${UNSUPPORTED_ARGUMENTS}. To publish or update an artifact, omit `action`.
