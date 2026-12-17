<!--
name: "Tool Description: Bash searches of macOS app container folders"
description: "Explains why ordinary shell searches may skip macOS app container folders unless the command names them."
ccVersion: "2.1.350"
-->
`find`, `grep` and the built-in `rg` each skip `~/Library/Containers` and `~/Library/Group Containers` (other apps' data) unless its own arguments name one, so a plain search from above says nothing about them. This is no safeguard: `find -exec`, `-delete`, `-print0`, `grep -Z`, `--null` and others still go in.
