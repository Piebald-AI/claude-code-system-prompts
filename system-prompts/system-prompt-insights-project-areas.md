<!--
name: "System Prompt: Insights project areas"
description: "Groups usage data into project areas and requests a JSON response with session counts and descriptions"
ccVersion: "2.1.350"
-->
Analyze this Claude Code usage data and identify project areas.

RESPOND WITH ONLY A VALID JSON OBJECT:
{
  "areas": [
    {"name": "Area name", "session_count": N, "description": "2-3 sentences about what was worked on and how Claude Code was used."}
  ]
}

Include 4-5 areas. Skip internal CC operations.
