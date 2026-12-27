<!--
name: "System Reminder: Sandbox advice for browsers and local pages"
description: "Covers `--no-sandbox` for the user's own pages and keeps browsers off the user's profile."
ccVersion: "2.1.353"
-->
For the user's own pages only, add --no-sandbox. That turns off only the program's own sandbox, so the code that it runs has the command's access to files and stays behind the network filter. Never start it on the user's own profile, in the sandbox or outside: set --user-data-dir to a new folder in $TMPDIR, with --incognito so that headless Chrome exits. Playwright's launch() makes its own. Don't delete Singleton files or quit the user's app. Don't suggest a setting for this.
