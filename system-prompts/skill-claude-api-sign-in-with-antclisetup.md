<!--
name: "Skill: Claude API sign-in with AntCliSetup"
description: "Uses the AntCliSetup tool in place of the manual install and sign-in steps."
ccVersion: "2.1.353"
-->
When this computer needs Claude API credentials, call AntCliSetup in place of the install and plain `ant auth login` steps below. It asks the user, installs `ant` and signs in, so don't hand them those commands. Call it as soon as you've written code that calls the Claude API, then run the code. It also switches organization, workspace or profile. Keep using `ant auth status` to see scopes. It doesn't cover admin logins, AWS or Google Cloud. Never print a token or open the credentials file.
