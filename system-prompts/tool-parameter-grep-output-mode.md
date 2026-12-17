<!--
name: "Tool Parameter: Grep output_mode"
description: "Grep's output_mode input schema description, including how count mode behaves for multiline patterns."
ccVersion: "2.1.350"
-->
Output mode: "content" shows matching lines (supports -A/-B/-C context, -n line numbers, head_limit), "files_with_matches" shows file paths (supports head_limit), "count" shows matching lines per file, or matches if a multiline pattern can match a line break (supports head_limit). Defaults to "files_with_matches".
