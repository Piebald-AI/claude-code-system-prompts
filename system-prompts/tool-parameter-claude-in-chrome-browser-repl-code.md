<!--
name: "Tool Parameter: Claude in Chrome browser_repl code"
description: "Explains how to write browser JavaScript and put any irreversible step in its own script after inspecting the page."
ccVersion: "2.1.350"
-->
Write JavaScript. You can use await at the top level. Write the script on more than one line, because an error message gives the line number. Do not use return at the top level.

End the script when you must read the page to decide what to do next, and always before a step that cannot be undone, such as submit, pay, send or delete. Run that step in a script of its own, after you have read the page as it is now. Enter in a form field can submit the form.

The browser's sign-ins are the person's. Do not sign out, change credentials or act on an account beyond what the task needs.
