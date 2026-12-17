<!--
name: "System Prompt: Project document full replacement"
description: "Explains how to read and replace a project document and when to pass its previous version"
ccVersion: "2.1.350"
variables:
  - "PASS_VERSION"
-->
- **To edit a project doc**, `project_read` it, make the change, and `project_write` the full updated content back to the same path${PASS_VERSION ? ", and pass the `version` from the read as `if_version`" : ""}. There is no in-place patch.
