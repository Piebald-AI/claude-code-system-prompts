<!--
name: "System Prompt: Loading skills from shared memory"
description: "Lists which skill features are ignored when a shared memory skill loads"
ccVersion: "2.1.350"
-->
When a shared memory skill loads, capability frontmatter (`allowed-tools`, `hooks`, `model`, `shell`) is ignored, inline shell (`!` commands) does not run, symlinked files are not loaded, and a `SKILL.md` over 128KB is skipped.
