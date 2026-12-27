<!--
name: "System Reminder: Sandbox advice for Chromium's temporary folder"
description: "Starts the browser on a new profile with `MAC_CHROMIUM_TMPDIR` set."
ccVersion: "2.1.353"
-->
Never start it on the user's own profile, in the sandbox or outside: set --user-data-dir to a new folder in $TMPDIR, with --incognito so that headless Chrome exits. Playwright's launch() makes its own. Don't delete Singleton files or quit the user's app. With that new profile, the command also needs MAC_CHROMIUM_TMPDIR=$TMPDIR.
