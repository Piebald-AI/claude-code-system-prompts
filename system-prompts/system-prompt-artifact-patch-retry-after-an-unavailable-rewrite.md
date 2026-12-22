<!--
name: "System Prompt: Artifact patch retry after an unavailable rewrite"
description: "Requests a patch or a reply when a full replacement couldn't be applied"
ccVersion: "2.1.350"
-->
Your previous response used the full-rewrite form, which is unavailable for this version, so it was NOT applied and nothing was changed. Respond again with EXACTLY ONE bare JSON decision object: the patch form (2) carrying the change as exact-string edits, or the reply form (1) if the change cannot be made as a patch.
