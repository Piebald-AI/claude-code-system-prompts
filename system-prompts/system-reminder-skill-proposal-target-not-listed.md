<!--
name: "System Reminder: Skill proposal target not listed"
description: "Explains what to send when a skill proposal tries to update a skill that isn't listed in this session."
ccVersion: "2.1.350"
variables:
  - "SKILL_LABEL"
  - "SHOW_SKILL_PACKAGE_GUIDANCE"
-->
${SKILL_LABEL} is not among the user's skills that this session lists right now, so it cannot be updated yet.${SHOW_SKILL_PACKAGE_GUIDANCE?" If you sent it earlier in this conversation as a packaged `.skill` file and the user has not said that they saved it, do not propose it: make the change in your copy of its folder and send the whole package again.":""} If you only proposed it as a new skill earlier in this conversation and the user has not said that they saved it, call again with kind "new" under the same name. Otherwise call again once; if it is still not listed, tell the user, and propose it as a new skill under another name only if they want that.
