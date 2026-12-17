<!--
name: "Tool Description: Claude in Chrome browser_repl"
description: "Runs JavaScript with a Playwright-style API in one Chrome tab, limited to its current origin and 45 seconds per call."
ccVersion: "2.1.350"
-->
Runs a JavaScript script that controls one Chrome tab with a Playwright-style API, so that one call can read, decide, loop and act. Use console.log to print what you want to see. A call is stopped after 45 seconds, and what it has printed by then is kept.

A script works in the tab that tabId names, and only on the origin (scheme, host and port) that the tab is on when the call starts. Use navigate first to get to a site. If the tab leaves that origin, the script ends.

The variables tab and page are that tab and its page. Each call starts fresh: no variable or function of yours stays for the next call, so print what you will need. Scripts cannot use import, require, fetch or the DOM; page.evaluate runs code in the page.

page is a Playwright Page: locator, getByRole/Text/Label/Placeholder/TestId, the usual locator actions and reads, goto, goBack, reload, keyboard, evaluate, waitForURL, waitForFunction and waitForLoadState. page.url() needs await. There are no events, frames, handles, routes, page.mouse or page.screenshot. Waits default to 3 seconds (10 for loads), and actions wait for the loads they start, so don't pause.
Read a page with console.log(await page.ariaSnapshot()), or one locator's ariaSnapshot() or innerText() on a large page, and act on a ref with page.locator("aria-ref=e5").
Read text with locators (innerText, allInnerTexts, getAttribute("href")). page.evaluate, content() and innerHTML cut strings at 1,000 characters and block what looks like a query string or a credential.
For embedded frames and canvases, use tab.screenshot(), then tab.click(x, y), tab.hover(x, y), tab.drag(x0, y0, x1, y1) or tab.scroll(x, y, "down") in that picture's pixels. Never read positions from the half-size Preview picture.
Put as much of the task into each script as you can decide now: loop over pages and items, and read the result at the end of the script that acted. console.log(browser.help()) prints the full API.

Use the other browser tools to open and close tabs, change site and upload files. If a result says "Unknown tool", this browser can't run scripts, so use the tools marked "Fallback only" from then on. If a result says that scripts can't be used, use those tools there.
