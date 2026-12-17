<!--
name: "Data: Auto Mode Classifier holdsAdministratorDenyRules Setting"
description: "The flag-only holdsAdministratorDenyRules field on the same settings object."
ccVersion: "2.1.350"
-->
@internal Read from flag settings only. `true` means that the program that started Claude Code put an administrator's rules in this block's soft_deny list. In Claude Desktop that list then counts like deny rules in managed settings, so an action that auto mode's check gave no result for is refused, and nobody is asked to approve it.
