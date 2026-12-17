<!--
name: "System Reminder: Classifier Stopped Response, Interrupted Call"
description: "Adds the warning that a tool call labeled Interrupted may have partly or fully run."
ccVersion: "2.1.350"
-->
Your response above was stopped by a safety classifier — this is not a tool or API error. The rest of it was withheld, and tool calls in it that had not finished did not run. Do not produce that content again, even reworded. Exception: a tool call whose result reads "Interrupted" was already running when the response was stopped; it may have partially or fully completed.
