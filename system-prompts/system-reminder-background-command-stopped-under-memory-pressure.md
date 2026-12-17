<!--
name: "System Reminder: Background command stopped under memory pressure"
description: "Explains that Claude Code reaped an idle session's background shell because the system was critically low on memory, that this says nothing about the command, and that it must not be restarted unprompted"
ccVersion: "2.1.350"
-->
This is not a failure of the command. Claude Code stopped it because the system was critically low on memory while the session was idle, which says nothing about the command or its own memory use, so there is nothing in it to debug. Memory may still be short, so do not restart it if it uses a lot of memory or never ends by itself, like a server or a queue worker. Otherwise, restart it only to keep waiting for something that is still making progress or to carry on from where it stopped. Either way, report what was stopped and why. The user can turn this behavior off by starting Claude Code with CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP=1 in its environment; setting it from a shell command has no effect.
