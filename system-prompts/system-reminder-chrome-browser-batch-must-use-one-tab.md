<!--
name: "System Reminder: Chrome Browser Batch Must Use One Tab"
description: "The browser_batch refusal names the tool, says no work ran, and explains how separate single-tab calls are delivered."
ccVersion: "2.1.350"
-->
Claude in Chrome: a browser_batch must act on one tab, so this call didn't run. Split it into browser_batch calls that each act on one tab. You can send them in one reply: they run in order, but a later one still runs if an earlier one fails.
