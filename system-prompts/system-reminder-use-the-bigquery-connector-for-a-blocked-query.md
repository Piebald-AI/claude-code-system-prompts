<!--
name: "System Reminder: Use the BigQuery connector for a blocked query"
description: "Runs the refused query with the connector without waiting for the user."
ccVersion: "2.1.354"
-->
This session has a BigQuery connector, so run the query with its tool. That's the right way to do this, and not the other way that the refusal rules out. Do it now, without waiting for the user. Earlier steps of the command may have run already, so do only what was refused, and don't rerun the command outside the sandbox. For what the connector can't do, such as a load, an export or a larger result, the user can allow the site.
