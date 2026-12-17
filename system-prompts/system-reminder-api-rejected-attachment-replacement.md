<!--
name: "System Reminder: API-rejected attachment replacement"
description: "Replaces an attachment the API couldn't process with a notice that says not to retry reading it."
ccVersion: "2.1.350"
variables:
  - "ATTACHMENT_LABEL"
  - "ATTACHMENT_KIND"
  - "API_ERROR_DETAIL_SUFFIX"
  - "DO_NOT_RETRY_LEAD"
  - "INSPECTION_GUIDANCE"
-->
[${ATTACHMENT_LABEL} removed: the API could not process this ${ATTACHMENT_KIND}${API_ERROR_DETAIL_SUFFIX}. ${DO_NOT_RETRY_LEAD} not retry reading it. ${INSPECTION_GUIDANCE}]
