<!--
name: "System Reminder: CodeHost rerun check not eligible"
description: "Explains what makes a failed check eligible for a rerun during a watch."
ccVersion: "2.1.350"
variables:
  - "HOST_RERUN_UNIT"
  - "HOST_RERUN_CONFIG"
-->
Claude Code didn't run this again: `check` must be a failed ${HOST_RERUN_UNIT} from the file's `checks`, as spelled there, the only one of its name, and of the commit that the branch stands at now, whose checks Claude Code can read. A watch runs a ${HOST_RERUN_UNIT} again once on each commit. ${HOST_RERUN_CONFIG.notFor} can't be run again.
