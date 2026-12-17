<!--
name: "System Reminder: doc_export missing output path"
description: "Explains that Claude needs an output path before the document export can write a file."
ccVersion: "2.1.350"
-->
doc_export wasn't run because without `path` Claude Code can't tell where it would write. Nothing was written. Name a document in the project folder in `output_path`.
