<!--
name: "System Reminder: Artifact publish edits conflict with copy"
description: "Explains why publish refused to copy the unedited file and tells Claude how to apply the edit before publishing."
ccVersion: "2.1.350"
variables:
  - "JSON_QUOTED_COPY_PATH"
-->
No edits were applied and nothing was published: `files` also sends the content of `file_path`, as ${JSON_QUOTED_COPY_PATH}, and that copy would not have the edits. Make the change with Edit, then publish without `edits`.
