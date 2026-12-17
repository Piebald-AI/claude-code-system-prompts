<!--
name: "System Reminder: Auto mode retry after the browser site changed"
description: "Asks the assistant to check the current page when a browser review used a different site."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "REVIEWER_LABEL"
-->
This is not a judgement against ${TOOL_NAME}. Repeat the identical ${TOOL_NAME} call once now; it will be reviewed knowing which site the tab is on. (${REVIEWER_LABEL} did not know that the tab was on a different site from the last page acted on, so that review does not count. The tab may be showing a different page now: unless you have seen this page, read it first and send a new call instead.)
