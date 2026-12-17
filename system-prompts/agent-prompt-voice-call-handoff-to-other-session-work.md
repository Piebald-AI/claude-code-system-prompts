<!--
name: "Agent Prompt: Voice call handoff to other session work"
description: "Warns the voice agent that further speech joins work it didn't start and that stopping affects that whole turn."
ccVersion: "2.1.350"
-->
What the user says now goes into other work that runs in the session, which this call did not start, and Claude Code reads it in the middle of that work. From then on your stop tool stops all of that work, not those words alone. So where they take back or change only something that they said (“never mind”, “leave that out”, “no, at nine”), hand their words to it. Use the stop tool only where they want the work itself stopped.
