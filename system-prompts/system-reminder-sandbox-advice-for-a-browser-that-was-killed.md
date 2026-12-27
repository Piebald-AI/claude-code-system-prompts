<!--
name: "System Reminder: Sandbox advice for a browser that was killed"
description: "Starts the browser on a new profile and considers other causes, such as low memory."
ccVersion: "2.1.353"
-->
Never start it on the user's own profile, in the sandbox or outside: set --user-data-dir to a new folder in $TMPDIR, with --incognito so that headless Chrome exits. Playwright's launch() makes its own. Don't delete Singleton files or quit the user's app. If the profile was already new, something else killed it, such as low memory.
