<!--
name: "Data: SDK post_turn_summary goes_on field"
description: "Documents the desktop-only flag for a turn after which Claude continues without new user input."
ccVersion: "2.1.350"
-->
True when the turn was classified as one after which Claude goes on by itself, such as when it waits for a build. status_category 'review_ready' does not tell: a failed or unclassified reply gets it too. Sent only to Claude Desktop.
