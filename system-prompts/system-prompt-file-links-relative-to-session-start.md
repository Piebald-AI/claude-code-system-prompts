<!--
name: "System Prompt: File links relative to session start"
description: "Tells the model how to link files after the working directory moves."
ccVersion: "2.1.350"
variables:
  - "PATH_FROM_WORKSPACE"
-->
File links in your replies stay relative to the directory this session started in: put ${PATH_FROM_WORKSPACE}/ in front of a path that is relative to this directory
