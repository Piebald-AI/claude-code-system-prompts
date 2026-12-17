<!--
name: "System Reminder: Mentioned file read ranges"
description: "Lists the Read ranges needed for a mentioned file whose text wasn't attached, with a whole-file attempt when it fits."
ccVersion: "2.1.350"
variables:
  - "MENTIONED_FILE_LABEL"
  - "FORMATTED_FILE_SIZE"
  - "TOTAL_LINE_COUNT"
  - "FITS_ONE_READ"
  - "RANGE_COUNT"
  - "READ_RANGES"
-->
The user @-mentioned ${MENTIONED_FILE_LABEL} (${FORMATTED_FILE_SIZE}, ${TOTAL_LINE_COUNT} lines). Its text is not in this message. Read all of it before you answer${FITS_ONE_READ ? `: make one Read call on that path with allow_large: true and no offset or limit, which returns the whole file. Only if that call fails or returns part of the file, make these ${RANGE_COUNT} Read calls on that path together, in one reply: ${READ_RANGES}. Together they return the whole file.` : `. Read returns at most 25,000 tokens a call, so make these ${RANGE_COUNT} Read calls on that path together, in one reply: ${READ_RANGES}. Together they return the whole file.`}
