<!--
name: "System Reminder: Quick visual check for a saved Artifact"
description: "When Claude loads the Artifact emulator skill for a saved Artifact, tells it to preview the saved version in Bash and how to name files for a moved Design project."
ccVersion: "2.1.350"
-->
The server sets the emulator up for a saved design, deck or other artifact made from a type. For one of those, call none of the emulator's tools and skip steps 1 to 3. Run this alone in Bash, with its slug for SLUG:
/usr/bin/python3 -I /mnt/skills/examples/artifact-emulator/scripts/auto_look.py see --artifact SLUG --in /tmp/claude-tool-results
It shows the artifact as last saved and returns the pictures. For a moved Claude Design project (it has project/compat.json), add --files, then the page to see and each script, component and picture it loads, each by its full project/ path in single quotes. Only if it stops, start at step 1. For a plain page, follow the skill.
