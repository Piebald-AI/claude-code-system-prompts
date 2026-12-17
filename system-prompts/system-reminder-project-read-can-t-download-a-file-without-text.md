<!--
name: "System Reminder: Project read can't download a file without text"
description: "Tells the assistant to explain why a project file with no readable text can't be opened here."
ccVersion: "2.1.350"
variables:
  - "PROJECT_FILE_PATH"
-->
project_read: "${PROJECT_FILE_PATH}" has no text to read, and this session cannot download a project's files; tell the user this file cannot be opened here.
