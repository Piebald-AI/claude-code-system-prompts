<!--
name: "Data: SDK bash_command cwd field"
description: "Defines where a host-sent shell command runs when it joins the conversation or runs beside it."
ccVersion: "2.1.350"
-->
Working directory for the command. Falls back to the session cwd when omitted. Where it joins the conversation, the command runs in the session's current directory and one naming any other directory is refused. Where the session's tools run on another machine, one naming a directory runs there instead, beside the conversation.
