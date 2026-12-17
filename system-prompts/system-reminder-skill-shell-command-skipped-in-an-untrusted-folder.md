<!--
name: "System Reminder: Skill shell command skipped in an untrusted folder"
description: "Marks missing shell output in a skill and tells Claude how the user can let the source folder's command run."
ccVersion: "2.1.350"
variables:
  - "SOURCE_FOLDER"
  - "SHOW_START_CLAUDE_CODE_ADVICE"
-->
[shell command not run: this file is in ${SOURCE_FOLDER}, a folder this session does not trust. Tell the user this output is missing. To let it run, they can add that folder with /add-dir${SHOW_START_CLAUDE_CODE_ADVICE?", or start Claude Code there and accept the trust dialog, which also trusts the folders below it, except separate git repositories":""}.]
