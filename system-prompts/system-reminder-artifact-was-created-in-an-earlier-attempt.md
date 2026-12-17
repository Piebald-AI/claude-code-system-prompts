<!--
name: "System Reminder: Artifact was created in an earlier attempt"
description: "Distinguishes the Artifact created in an earlier attempt from any files published during the current retry."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_ARTIFACT_URL"
  - "ARTIFACT_VERSION"
  - "FORMATTED_ARTIFACT_TYPE_URL"
  - "ARTIFACT_TYPE_RELEASE"
  - "FORMATTED_PUBLISHED_PATH"
-->
Created a new Artifact at ${FORMATTED_ARTIFACT_URL} (version ${ARTIFACT_VERSION}) from the Artifact type ${FORMATTED_ARTIFACT_TYPE_URL} (release ${ARTIFACT_TYPE_RELEASE}) in an earlier attempt of this call. This attempt created nothing new${FORMATTED_PUBLISHED_PATH === undefined ? "" : `, and published ${FORMATTED_PUBLISHED_PATH} and any \`files\` to it`}.
