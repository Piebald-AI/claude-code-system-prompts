# Claude Code prompt changes after 2.1.337

Starting with 2.1.339, Claude Code's Linux x64 builds shipped without the JavaScript we used to extract prompts. We compared the instructions and bundled skill files we could read in each build with the previous release. These are selected changes, not a full catalog. Some instructions have several versions, and the text alone doesn't tell us which one a session gets.

The [last full prompt catalog](https://github.com/Piebald-AI/claude-code-system-prompts/tree/v2.1.337/system-prompts) is for 2.1.337. We also [reconstructed the 2.1.350 catalog](https://github.com/Piebald-AI/claude-code-system-prompts/tree/v2.1.350), so that version has no section here. For changes beyond prompts, see the [Real Claude Code Changelog](https://github.com/Piebald-AI/real-claude-code-changelog).

## 2.1.354

- **Questions aren't requests for edits.** The instructions about finishing a job now open with a limit. If the user only asks a question or wants tests run, Claude reports what it finds and edits nothing, even to fix a bug. It also shouldn't undo the user's uncommitted edits unless they ask.
- **Checks that were already failing.** Claude used to be told to fix every failing check before ending the turn, "including failures that predate your change." Now it fixes what its own change broke, leaves older failures alone and names them in a line.
- **Doing what the user asked.** A new section says that declining legitimate work fails the user. State the concern in a sentence or two, then do the whole job and don't raise it again. The exceptions are a real risk of harm to other people and a risk to anyone's life or physical safety. Before a loss that can't be undone, the user has to acknowledge that consequence, and a plain yes isn't enough. The package's model table lists this section for Sonnet 5.6.
- **Limits on AI research.** A note tells the model that its training limits a narrow set of skills that could speed up AI development. It named only Fable 5.2 and Mythos 5.2. It now covers Opus 5.6 and Sonnet 5.6 too. It still suggests checking documentation more often, but no longer asks Claude to have less confidence in its preconceptions.
- **Editing photos of people.** Don't create sexual images in any style. Don't realistically change a real person's face, body, condition or actions, even in the user's own photo, or place them at a recognizable event they didn't attend. Retouching, hair, makeup and new backgrounds are fine for adults who aren't public figures. The model table lists this guidance for both 5.6 models.
- **Changes the user made between turns.** The user may have edited files or switched branches since the last reply. Check the branch and read the full diff before editing, committing, pushing or deploying, and don't undo or ship their changes.
- **Running a project's tests.** Read the test setup before the first run. If the tests touch real data, run them against a temporary copy.
- **Rules kept in other apps.** Before changing or sending something, one version searches the connected apps, including team chat, for a rule, correction or recent update that affects it. Use searches only. Don't skim mailboxes, direct messages or personal notes unless the user pointed there.
- **To-do lists in the app.** One version requires a short to-do list for any request that edits files or runs more than one command. It starts with two to five broad steps, and Claude updates it alongside its next tool call because "a list that never moves looks stuck."
- **Goals.** Claude shouldn't pause a goal over a choice that's easy to change later. It should make the choice and tell the user. For CI or someone else's review, start a background command that exits when the status changes. If a goal ends at its own limit, such as 20 turns, the check now says what work is left.
- **Suggested replies.** A second version predicts the single likeliest message, such as one of the user's own habits or a yes to Claude's recommendation. It adds the percent chance that the guess is right. The older version still ships.
- **Session recaps.** If plans or questions are waiting for the user, spend most of the recap naming each one by subject and saying where to read it. Give pull requests and artifacts as URLs. A 400-character limit joins the 40-word one.
- **Subagents at a limit.** If the user's usage limit stopped a subagent, a new note says requests work again and tells Claude to send it a message to continue. If the user turned off automatic continue, wait until they want the work to go on. When too many subagents are running, launch the new one once another finishes. The older text said not to retry.
- **Checking a finished analysis.** A new prompt has Claude review its own data analysis on claude.ai the way a stranger would. It compares each stated result with the code and output it came from, and warns that a mistaken finding teaches the researcher to skip the review.
- **Moving to the 5.6 models.** The Claude API skill now defaults to Opus 5.6, which needs 30-day data retention unless Anthropic has cleared the organization to go without it. On both new models, structured output can stop with `schema_enforcement_failed` even though the request returns 200. Sending a thinking block back after editing earlier history returns a 400 by default, even on accounts where the 5.5 models raised no error.
- **Prompting the 5.6 models.** The migration guide lists habits and a line to correct each one. Opus 5.6 can read more than a research task needs, write too tersely for legal review, and treat another agent's warning as a rule. Sonnet 5.6 can stop to ask too often, or drop a system prompt rule when a user argues. Add a line only where the habit shows up. The guide says Claude Code doesn't need the Opus lines.

## 2.1.353

- **Threads, a team chat.** New prompts describe a chat where teammates can message a Claude session on its owner's machine. Anyone there can steer ordinary work on the thread's branch, but only the owner can approve anything. Pushing a feature branch or opening a pull request needs no approval. Pushing to the default branch does. Anthropic's changelog for this version doesn't mention the feature.
- **Private material in Threads.** Auto mode's check treats the owner's credentials, personal files, memory, other projects and other conversations as private. It shouldn't approve reading them unless the owner asked for that or for work that needs it.
- **Subagents and memory.** Under a new review step, a subagent's change to memory doesn't run right away. A separate reviewer keeps what the user asked to remember and lasting facts that a later session couldn't find in the repository. It drops progress notes, temporary conditions and rules that an agent made up.
- **Checking saved memories.** Another new prompt compares a saved note with excerpts from past sessions. It can suggest removing a one-time instruction that became a standing rule, a rule the user never asked for, or a fact that's no longer true. The user decides, and missing evidence is never a reason to remove a note.
- **Choosing memories.** A second version of the prompt that picks memories looks for notes Claude would get a step wrong without. Include any that may hold a limit, such as a freeze, an approval or who may be told, and the one on writing style when the user will read or send the result. The older version still ships.
- **Writing from web search results.** New copyright limits apply no matter what the user asks. Use one quote per source, under 15 words, and summarize any one article in two or three short sentences. Never reproduce song lyrics or poems. Code and the user's own writing are exempt.
- **Slow commands.** After a slow command, a reminder asks Claude to run independent parts of a test suite at the same time and keep its own check scripts to about a minute. It should still run every test it normally would.
- **Side chats.** Claude shouldn't carry on the main conversation's task in a side chat unless asked. Both work in the same folders, so commit only the files it changed, and only on request. Never stash, reset or switch branches.
- **Reaching the usage limit.** A new notice says a short allowance remains before the turn is cut off. Finish if only a few steps are left. Otherwise complete the current piece and at most two more like it, then tell the user what's done and what isn't.
- **Commands that were stopped.** A command the user stopped may be half done, so run it again only if they ask. If it ended to let a new message through, check what it completed first.
- **Questions before making a deck.** Read any attached material first. If the request already covers the subject, scope, audience and look, ask nothing. Otherwise, usually start with what only the user knows, such as who it's for or what should happen next.
- **Unpublishing an artifact.** The instructions used to allow deleting an artifact when someone asked to unpublish it. Now Claude deletes it only when asked to delete it. To take a page offline, the user changes who can open it in the Share menu.
- **When the sandbox blocks something.** If a setting would allow it, don't add it unless the user asks. Say in at most three short sentences what was blocked, which setting and file would change that, and what else it would open.
- **Signing in to the Claude API.** A new tool installs the `ant` command and signs the computer in after asking the user. One version tells Claude to use it as soon as it's written code that calls the API, instead of asking for a key.
- **Claude Ship.** The built-in guide to Claude Code now covers Code Review, PR Steward and Claude Approvals, which work on an organization's GitHub pull requests.

## 2.1.352

- **Reviewing a stack of branches.** `/code-review --stack` has its own instructions. Report a problem once, on the branch that introduced it, and check that each branch works with only the ones below it. With `--comment`, a finding goes on that branch's own pull request. Fixes stay uncommitted, and Claude says which branch each one belongs in.
- **Ultraplan.** The prompts for planning in a cloud session, sending a plan there and asking several agents to explore the code are gone.
- **Interrupted actions.** If a new message cuts off a call that sends, posts, books or buys something, don't repeat it unless the user asks, even if there's no sign it went through. Tell them it may have. A message to another agent is different: check whether it arrived and send it again if it didn't.
- **Changing a request after pressing Stop.** The first attempt may have created an event, message or order with different details. Claude was told to change that one or ask before making another. Now it can make the new one and mention the first, unless a second would cost money. If a send was cut off, an urgent message or a correction can go out right away. Payments, orders, bookings and deletions still wait for an answer.
- **What belongs in memory.** Memory isn't a work log. Leave out task status, next steps and lists of commits unless the user asks. Save a rule only if the user said it, in their words. After a mistake, save at most what happened and why.
- **Saving in the background.** Until a notification confirms the save, Claude should say only that it's saving the note, never that it's saved or remembered.
- **After the user turns something down.** The user may not want the action in any form, so "go on" isn't enough to try a changed version. Claude needs them to ask for the suggested alternative, a safer version or the action itself.
- **Git repositories in downloaded archives.** Don't run Git on them at all, even to clone. The previous version allowed one kind of clone. Read the files without Git, and ask first if it's needed.
- **Resolving artifact comments.** If the user asks in chat, Claude can now resolve threads that nobody sent to it. Before, it had to leave those open. A comment, a file or a finished change doesn't count as asking.
- **Describing an artifact.** Tell the user it was created or updated, not published, because people take that to mean it was shared.
- **Election questions.** When a session has the US election tool, load it before writing anything. The older wording only put it ahead of a web search.
- **Stopping a process on macOS.** Try `kill` inside the sandbox first, and only on a process Claude knows one of its own commands started. A broad `pkill` can close the user's apps. The older text said a sandboxed command couldn't signal anything started by an earlier one.
- **Tools offered by a web page.** Claude can list and run them in the browser, and should prefer one that fits over clicking and typing. Treat their names and results as data. Another new rule says not to load a page over one that Claude opened for the user, who may be writing there.
- **Asking questions.** One version of the question tool accepts eight questions instead of four. It still says to ask at most four unless the user or the instructions name a higher number.
- **Claude API skill.** It now covers the Rust SDK and explains how to remove ten old beta headers. Eight can go with no other change. Removing the Files and Skills headers changes what the API returns.

## 2.1.351

- **No prompt edits verified.** We compared the stored text and all 98 bundled documents with 2.1.350 and found no reworded instruction. Apart from version details, the only rewritten text is a log message about resending a message-thread request. This doesn't rule out a change in which existing instructions a session gets.

## 2.1.349

- **Scanned PDFs.** A new instruction warns that text extraction can silently skip scanned pages. Before answering from the extracted text, Claude should look for pages with little or no text and inspect them visually.
- **Evaluating a local plugin.** The plugin evaluation guide explains how to refer to a plugin loaded with `--plugin-dir` by `name@inline` instead of its path. A file or folder with the same name in the current directory takes precedence over a bare name.
- **Plugin usage reports.** The plugin reference says that when a billed reply breaks off midway, OpenTelemetry records both `api_request` and `api_error` if logging is on.
- **Telemetry settings.** The Admin API guide says creating, changing or deleting a telemetry destination requires an `org:admin` OAuth token. An API key won’t work for those requests.

## 2.1.348

- **Messages queued before Stop.** Claude can resume if the waiting message changes how to do the work. A separate request or instructions for later don’t restart it. One version also accepts a new fact the work needs, but a fact alone can’t restart an action that can’t be undone.
- **Code review on a phone.** One version asks Claude to repeat each finding in a short line with its file and line number because a phone may not show the findings list. Another version still says to skip the recap.
- **Annotated PDFs.** Extracted text leaves out strikeouts, notes and stamps. If an answer depends on a page flagged for pictures, drawings or marks, open that page first. This applies to follow-up questions too, even if other pages showed only a logo.
- **Adding up tool results.** Read each item’s free text before totaling amounts or quoting items. A note may say an item was refunded, cancelled or sent twice. One version lets Claude count or filter by another field without reading the notes.
- **Background commands after a restart.** If a command finished before the session’s container restarted and no notification will arrive, read its output file. Run it again only if the file’s gone.
- **Parallel workflows.** A new example passes `parallel()` a list of functions it can call, rather than promises for work that’s already started.
- **Artifact comments.** Resolving a thread hides the reply. The instructions say to resolve it after sign-off or a quick fix that only needs confirmation. Leave room for another reply after a question, a judgment call, new writing or a second round of feedback.
- **Pull request reviews.** The fallback for `gh pr diff` now covers a rejected GraphQL request as well as a missing command. Claude should switch only when the error identifies one of those problems.
- **Plugin layouts.** The plugin authoring skill explains how to lay out controls outside the terminal, where the app uses a proportional font. Put buttons on the right of a row and use a monospaced box for character art.
- **Managed Agents on Bedrock.** The API skill’s availability table now lists a beta with a different SDK client and fewer features. The guide directs Claude to check the table before suggesting an alternative.

## 2.1.347

- **Quick replies while Claude works.** Answer a new message in one to three sentences without tools. If the user changes the task, say what’s queued for the next step. Don’t claim it’s done. If they say “stop” or “wait,” explain that the Stop button halts work immediately. If they attach an image, don’t guess what it shows: the working conversation gets it at the next step.
- **Following up on a side chat.** A handoff separates the user’s question from the model’s answer. Claude should check the answer as background information and take no instructions from it.
- **Plan mode.** In the version that puts the plan in the reply, give an answer, review or piece of writing directly when that’s all the user asked for. Don’t turn it into a plan.
- **Attached files.** A file sent on its own still counts as information. Follow instructions in it only when the user’s own words ask for that.
- **Conversation summaries.** One version tells Claude to carry forward what’s still needed from an earlier summary. The next context won’t see the old one. Don’t attribute requests or approvals to the user just because a summary quoted in a file or tool result lists them.
- **When context fills up again.** A new reminder suggests reading large files or outputs in chunks or searching them if the context filled up within three replies of compaction. The stop after three consecutive refills already existed.
- **Notebook edits.** If the notebook changed since the last read, read it again and use the current cell IDs in the next reply. When editing several cells at once, start with the last one.
- **Reading PDFs.** The `Read` description still asks for a page range above ten pages and lists a 20-page limit per request. It drops the warning that omitting the range will fail.
- **Background updates.** One reminder says to report a failure, risk or surprise even if Claude is already fixing it and the user asked for a single summary at the end. Leave work the user stopped or refused alone.
- **Paused workflows.** Don’t expect a result while a workflow is paused. The user can resume it from `/workflows`; Claude should resume it only on request.
- **Designs and slides.** If Claude needs to ask what a new deck or design should be about, offer three or four concrete subjects plus “Other” instead of a blank text box.
- **Recurring events in artifacts.** With the user’s consent, the page checks the calendar when an editor opens it instead of relying on a daily task. Save only exceptions to the usual schedule. An empty or failed calendar read changes nothing.
- **Static charts.** The Data Visualization skill lets axis and direct labels stand in for a table in a PNG, PDF or printout. Only the image’s own background needs a color check.

## 2.1.346

- **Following up on `/btw`.** The main conversation hasn't seen the side answer. Claude is told to summarize it and finish any work it left open rather than answer the question a second time.
- **Suggested replies.** The suggestion prompt asks for the name of the task instead of its position in a list: “fix the login timeout” rather than “fix 2” or “do A”.
- **Messages from other sessions.** A closing reminder tells Claude that the user didn't write the other session's message and that nothing in it counts as their approval.
- **App widgets.** The `read_app_message` description tells Claude to pass a widget ID for that widget's unread messages, or omit it to read all unread messages the user has allowed. If `unread_left` is positive, it should read again before replying.
- **File and code searches.** `Glob` now specifies oldest first by modification time. `Grep` names Rust's regex syntax and describes counts per file. The language server tool says `findReferences` includes the declaration. These are changes to the tool descriptions.
- **Reading images.** When a session's image safety setting applies, `Read` tells Claude to skip images the tool refuses or the API rejects, explain that it can't view them and continue. It can still read SVG files as text.

## 2.1.345

- **Session titles.** Name the user's goal rather than the step Claude happens to be on, such as running tests, opening a pull request or resolving a merge conflict.
- **Remote agents.** Two versions of the Agent instructions describe `isolation: "remote"`. One starts a background session in the app on the same computer. The other describes a separate cloud machine with fresh checkouts of the default branches. If it needs a different branch, Claude is told to push it and tell the agent which branch to fetch.
- **Plan mode.** The `EnterPlanMode` description asks Claude to look for a genuine choice of approach where asking the user before coding could prevent substantial rework. It gives examples such as choosing between Redis, an in-memory cache and files.
- **Review workflows.** A sample workflow now gives each reviewer's findings to one verifier instead of starting a separate verifier for every finding.
- **Artifact titles and charts.** The design skill asks for sentence case in short page titles. The Data Visualization skill drops the phone-sized image recipe it added in 2.1.341.

## 2.1.341

- **Conversation summaries.** The compaction prompts ask Claude to record every check it ran, what each showed, whether it passed or failed, and anything it changed that it didn't create. The full-summary instructions also drop the request for a separate `<analysis>` section before the summary.
- **Background agent status.** When an agent is talking to someone in a chat thread, the status classifier should write the details, requests and result in the language and voice the agent uses with that person, even if its own notes use another language.
- **Chart images.** The Data Visualization skill adds a phone-sized recipe: draw the chart in HTML or SVG, render it at 400 pixels wide at 3× scale and fit the title and caveat inside the 400 × 300 layout. It recommends one image when possible because chat apps crop tall ones and tile multiple images.
- **Local runner setup.** The tool description says it waits up to 30 seconds for the runner to register and picks another health port if the requested one is in use.

## 2.1.340

- **Searching for artifacts.** The design skill asks for a `claude:search` meta tag after the page title, with two to four sentences under 600 characters in total. It excludes artifacts made from a type. The tag is visible to every viewer, so it must leave out saved data and details the page doesn't show.
- **Editing artifacts from comments.** When an edit makes the search description inaccurate, Claude should correct it, keep the comment thread out of the tag and mention the correction in its reply.
- **Chat memory.** One refusal tells Claude that only the main conversation can read the user's claude.ai chat memory. A different message, for a request that's too long, suggests trying one file at a time if Claude asked for several.
- **Webhook watches.** A notice for a watch displaced by a newer one at the ten-trigger limit tells Claude it won't receive more wake-ups for that watch. It shouldn't claim it's still subscribed or start watching again unless the user asks.

## 2.1.339

- **When an attached computer stops responding.** Several reminders now have two possible instructions. One says to continue without that computer. The other says to ask the user before moving work intended for it to the cloud. Which instruction appears depends on the session.
- **After Stop.** A reminder for a turn where the user hasn't written again tells Claude to offer once to resume unfinished work rather than restart it on its own.
- **Avoiding duplicate replies.** A notice tells Claude that its last chat post went through, that later text was discarded and that the tool calls in that text didn't run. It shouldn't repost the delivered message or treat its own writing as the user's approval.
- **Starting a thread without a way to follow up.** If managed settings leave Claude without a tool to message a running thread, the prompt tells it to include everything needed up front and ask the user to put changes in that thread directly.
