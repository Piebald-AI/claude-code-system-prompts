<!--
name: "Tool Description: CodeHost"
description: "The CodeHost name and full non-GitHub review tool description are set together; P820 is the nearby offer rule. The catalog's Steward skill doesn't replace the tool description."
ccVersion: "2.1.350"
-->
Acts, in the user's name, on the one merge request or pull request that this session's /steward or /ship watch looks after, on a code host other than GitHub. Claude Code makes the call itself, with the sign-in that git keeps. `request` is that request's address or number, exactly as the pass gives it. Any other is refused.

Use it only as the watch's own instructions say.

- `action: "reply"` posts `text` as a comment. With `thread`, the `node` of a thread in the file of comments that this pass was handed, it goes under that thread. Without it, it is a plain comment on the request, which answers the plain comments that wait. You can reply once to each thread in a pass, and once to the plain comments. You can reply again after somebody else writes there or edits their words, or when the user asks you to in a message of their own. Answer a note that is marked as internal only under its own thread.
- `action: "resolve"` resolves `thread`, once your reply to it is posted. It takes no `text`.
- `action: "summary"` posts `text` as the one comment on the review that this run made, with no `thread`. A watch posts only one, unless the user asks you for another in a message of their own.
- `action: "rerun"`, only where the pass offers it, runs `check` again, a failed job from the file's `checks`. It takes no `thread` and no `text`. A watch runs a job again once on each commit.

Claude Code adds a hidden line ahead of the text so that it can recognize its own replies, and refuses some texts that break the watch's rules on what you write.
