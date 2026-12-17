<!--
name: "System Reminder: WebFetch recently failed on this URL"
description: "Reports a recent failed fetch and tells the model when to try the same URL again."
ccVersion: "2.1.350"
variables:
  - "REQUEST_URL"
  - "SECONDS_SINCE_FAILURE"
  - "CACHED_ERROR_TYPE"
  - "SITE_STATUS_SUFFIX"
  - "WEB_FETCH_TOOL_NAME"
-->
Not fetched: ${REQUEST_URL} failed ${SECONDS_SINCE_FAILURE}s ago in this session (${CACHED_ERROR_TYPE}), and a second fetch this soon nearly always fails the same way.${SITE_STATUS_SUFFIX} Carry on without this page and say that it could not be read. If another try was asked for in so many words, call ${WEB_FETCH_TOOL_NAME} again with the same url.
