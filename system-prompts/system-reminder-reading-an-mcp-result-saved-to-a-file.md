<!--
name: "System Reminder: Reading an MCP result saved to a file"
description: "Reports where the result was saved, explains how to read it, and identifies extra text fields the preview leaves out."
ccVersion: "2.1.350"
variables:
  - "CARRIED_MARKERS"
  - "RESULT_SIZE_DESCRIPTION"
  - "RESULT_FILE_PATH"
  - "RESULT_FORMAT"
  - "RESULT_FILE_TRUNCATED"
  - "PRECEDING_RESULT_NOTE"
  - "HAS_ADDITIONAL_OMITTED_TEXT_FIELDS"
  - "OMITTED_TEXT_FIELDS"
  - "FORMATTED_OMITTED_CHARACTER_COUNT"
  - "FILE_IS_SINGLE_LINE"
  - "USE_JQ_FOR_SINGLE_LINE"
  - "FORMATTED_PREVIEW_CHARACTER_COUNT"
  - "RESULT_PREVIEW"
  - "POST_PREVIEW_NOTE"
-->
<persisted-output>
${CARRIED_MARKERS}Result (${RESULT_SIZE_DESCRIPTION}) has been saved to ${RESULT_FILE_PATH}.
Format: ${RESULT_FORMAT}
${RESULT_FILE_TRUNCATED?"The file has only the first part of the result, so it may not parse as JSON, and a count covers only that part.\n":""}${PRECEDING_RESULT_NOTE}${HAS_ADDITIONAL_OMITTED_TEXT_FIELDS?`The note leaves out the text in ${OMITTED_TEXT_FIELDS} (${FORMATTED_OMITTED_CHARACTER_COUNT} characters in all). Print and read that too.\n`:""}${FILE_IS_SINGLE_LINE?(USE_JQ_FOR_SINGLE_LINE?"The file is one line. Use jq on that path to process it.":"The file is one line. Slice it by character range, for example with cut -c1-2000, or use jq if it is JSON."):`Use grep/jq/head on that path to process it; use Read with offset/limit only if you need to page through it.`}

Preview (first ${FORMATTED_PREVIEW_CHARACTER_COUNT} chars):
${RESULT_PREVIEW}
…
${POST_PREVIEW_NOTE}</persisted-output>
