<!--
name: "Data: Windows cloud session tool consent rules"
description: "Shows Windows users how cloud tool access handles deny rules, hooks, approval, and programs opened by the session"
ccVersion: "2.1.337"
-->
Your deny rules on this computer still apply. On Windows, command hooks, prompt hooks, agent hooks, and hooks that call an MCP server this computer starts don’t run for what a cloud session does here. If one of these hooks would run before an action, the cloud session asks you to approve the action instead. A hook that would run after the action is skipped. Commands aren’t sandboxed. In the Claude desktop app, programs a cloud session opens can close when it disconnects or when the app exits or updates, so unsaved work can be lost.
