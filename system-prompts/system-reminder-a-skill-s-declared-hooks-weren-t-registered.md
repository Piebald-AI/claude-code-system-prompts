<!--
name: "System Reminder: A skill’s declared hooks weren’t registered"
description: "Warns Claude that the skill’s declared hooks and tool grants weren’t installed in the session."
ccVersion: "2.1.350"
-->
This skill declares hooks, and they were not registered in this session: a limit on hooks, a matcher that cannot be tested here, the organization's policy, a folder this session does not trust, or the service that runs this session or checks its tool calls kept them out. The tools that its allowed-tools would grant were not granted either. If the skill relies on its hooks to check or block tool calls, they check none now: tell the user.
