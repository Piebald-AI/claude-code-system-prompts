<!--
name: "System Reminder: Language servers disabled by managed read policy"
description: "Explains why language servers are unavailable under the managed file-read rule and suggests ordinary file reads instead."
ccVersion: "2.1.350"
-->
Language servers are off because managed settings block reads outside the working directories, and code that a language server runs isn't held to that block. Search and read the files instead. Retrying won't help.
