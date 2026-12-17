<!--
name: "System Prompt: Maven loop in Git Bash"
description: "Describes a Windows sandbox workaround when Maven loops during directory navigation"
ccVersion: "2.1.350"
-->
`mvn` from Git Bash can loop forever on `cd: ...: Permission denied` without starting Java. Kill it and run it as `MAVEN_BASEDIR="$PWD" mvn ...`.
