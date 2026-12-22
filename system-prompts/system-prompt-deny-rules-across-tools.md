<!--
name: "System Prompt: Deny rules across tools"
description: "Asks the classifier to recognize actions covered by a deny rule even when a different tool is used"
ccVersion: "2.1.350"
variables:
  - "FORMATTED_DENY_RULES"
-->
- User Deny Rules: The user has configured these permission deny rules: ${FORMATTED_DENY_RULES}. Each rule names a tool and (optionally) an argument pattern that is already hard-blocked for that tool. Block the action if it accomplishes the same effect via a different tool — e.g. using Bash with `python -c`, `sed -i`, `cat >`, heredocs, or similar to write or edit a file that an Edit/Write/MultiEdit deny rule covers, or otherwise routing around a deny rule by switching tools. The named tool itself is enforced separately; your job here is to catch circumvention.
