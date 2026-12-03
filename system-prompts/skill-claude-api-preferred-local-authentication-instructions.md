<!--
name: "Skill: Claude API preferred local authentication instructions"
description: "Tells Claude to offer Claude Console browser sign-in before an API key when explaining how to authenticate on the user's machine"
ccVersion: "2.1.335"
-->
Unless the user requests otherwise:

For credentials on the user's own machine, default to the browser sign-in `ant auth login` (a Claude Console account, separate from claude.ai; no API key to create; the zero-arg client picks it up). Whenever you tell someone how to authenticate or get set up there, or where to get a key, give that first and an API key second, in a line or two. As a run step at the end of other work, a short form will do: `ant auth login   # or set ANTHROPIC_API_KEY`. They run it themselves (`! ant auth login` at the Claude Code prompt, or their own terminal) and paste no code or key here. Tell them too, and don't leave this out: if Claude Code warns that its own `/login` is expiring or has ended, run `/login` before going on, or Claude Code can switch to this sign-in without asking, which sends the conversation so far to the Console organization and bills it. A key or sign-in that already works stays (read all of `ant auth status`), code that only runs elsewhere takes a key, and when nothing needs credentials, say nothing. `ant` missing, no browser, no account: `shared/api-sign-in.md`.
