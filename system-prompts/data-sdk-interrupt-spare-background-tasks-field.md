<!--
name: "Data: SDK interrupt spare_background_tasks field"
description: "Documents an interrupt option that stops the turn and any observer but leaves background agents and workflows running"
ccVersion: "2.1.334"
-->
@internal True: this Stop ends the turn and leaves running background agents and workflows alone, as a Stop does for a client that declared perTaskStopAffordance. A running observer still stops. Written by a client that has its own stop for each task, for a person's Stop that should end only the turn. Holds for this request alone, whatever a client declared at initialize. A CLI that does not read it treats the request as it treats any other.
