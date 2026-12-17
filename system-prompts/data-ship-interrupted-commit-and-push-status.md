<!--
name: "Data: Ship interrupted commit and push status"
description: "Explains what /ship did before it stopped, where to check for staged or pushed work, and whether the next run will ask again"
ccVersion: "2.1.350"
variables:
  - "SHIP_STAGE"
  - "STOP_RESULT"
  - "SHIP_COMMAND"
  - "STOP_OPTIONS"
  - "PULL_REQUEST_NUMBER"
  - "PERMISSION_SAVE_RESULT"
  - "BRANCH_NAME"
  - "INCLUDE_END_NOTE"
-->
${(() => {
  const late = "That answer came too late, or this session changed meanwhile.";
  const uncertainCommit = "A file that /ship meant to leave out may be in its new commit, and more than one commit may be new. Stop any commands Claude is still running here, in any session: then git log --stat shows them. /ship or /steward, here or in a terminal, may push them, so look them over first, and take back what isn't right. /ship couldn't confirm what was committed.";
  const noAnswer = "/ship got no answer that it could read as Allow or Deny.";
  const wrongWindow = "/ship takes an answer only where you ran it, in VS Code or the desktop app, not over remote control, and it couldn't confirm that this one was given there.";
  const publicRepo = "This repository is public, and from this window /ship doesn't push to a public one.";
  const autoMerge = "Auto-merge may have been turned on for your pull request since you were asked, and GitHub could then merge what nobody has reviewed. Its page shows whether it's on.";
  const when = ["before it did anything", "during the commit", "before it pushed anything", "during the push"][SHIP_STAGE - 1];
  const reason = [late, uncertainCommit, noAnswer, wrongWindow, publicRepo, autoMerge].find(text => text === STOP_RESULT?.text)
    ?? (STOP_RESULT?.word === "no_answer" ? noAnswer : STOP_RESULT === undefined || STOP_RESULT.word === "stopped" ? `You stopped ${SHIP_COMMAND} ${when}.` : undefined);
  const shownReason = STOP_OPTIONS?.instead ?? reason;
  const host = STOP_OPTIONS?.host;
  const hostName = host ?? "GitHub";
  const requestKind = host !== undefined ? "request" : "pull request";
  const hasRequest = PULL_REQUEST_NUMBER !== undefined;
  const request = host !== undefined ? "your request" : `pull request #${PULL_REQUEST_NUMBER}`;
  const terminalHelp = `${SHIP_COMMAND} in a terminal shows why.`;
  const next = reason === wrongWindow
    ? `Run ${SHIP_COMMAND} again, and answer there. If you did answer there, turn remote control off first (run /rc).`
    : reason === late
      ? `Run ${SHIP_COMMAND} again.`
      : PERMISSION_SAVE_RESULT === "may_be_saved"
        ? `${reason === autoMerge ? "Once auto-merge is off, the" : "The"} next ${SHIP_COMMAND} might go ahead without asking: your user settings have a Ship rule. To be asked each time, remove it in /permissions.`
        : PERMISSION_SAVE_RESULT === "saved"
          ? `${reason === autoMerge ? "Once auto-merge is off, the" : "The"} next ${SHIP_COMMAND} here won't ask first.`
          : `${reason === autoMerge ? "Once auto-merge is off, a" : "A"} new ${SHIP_COMMAND} asks again.`;
  const status = [
    reason === publicRepo
      ? `${shownReason} ${hasRequest ? "Push to your pull request" : `Open the ${requestKind}`} yourself, then run ${SHIP_COMMAND} again.`
      : shownReason ? `${shownReason} No changes were made. ${next}` : `${SHIP_COMMAND} didn't commit or push anything. ${terminalHelp}`,
    `${shownReason ? `${shownReason} It pushed nothing.` : `${SHIP_COMMAND} couldn't finish the commit, and pushed nothing.`} ${hasRequest ? "Work may be" : "The checkout may be on a new branch now, with work"} staged or committed${hasRequest ? " now: git status and git log show" : ": git status shows"} it.${shownReason ? "" : ` ${terminalHelp}`}`,
    `Your work is committed on ${BRANCH_NAME}, in this checkout only. ${shownReason === undefined ? `${SHIP_COMMAND} pushed nothing. ${terminalHelp}` : shownReason} On that branch, git reset HEAD~1 would take the commit back and keep the files.`,
    STOP_RESULT?.isShownLate
      ? `${SHIP_COMMAND} pushed your commits, but ${hostName} doesn't show them on ${hasRequest ? request : `the ${requestKind}`} yet. Run ${SHIP_COMMAND} again in a moment.`
      : `${shownReason === undefined ? `${SHIP_COMMAND} couldn't finish. ${terminalHelp}` : shownReason} ${hasRequest ? `Your newest commits may or may not be in ${request} by now: its page shows that.` : `${BRANCH_NAME} may or may not be on ${hostName} by now, and a ${requestKind} may be open: the repository's page there shows both.`}`,
  ][SHIP_STAGE - 1];
  const more = STOP_OPTIONS?.more;
  const message = `${status}${more === undefined ? "" : more}${INCLUDE_END_NOTE === undefined || INCLUDE_END_NOTE ? ` ${SHIP_COMMAND} is over: nothing is left to do for it.` : ""}`;
  return PERMISSION_SAVE_RESULT === "saved"
    ? message.replace("since you were asked", `since ${SHIP_COMMAND} began`).replace(late, `This checkout or session changed meanwhile, so ${SHIP_COMMAND} stopped.`)
    : message;
})()}
