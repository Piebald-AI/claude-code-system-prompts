<!--
name: "System Reminder: NotebookEdit cell changed since it was read"
description: "Explains why NotebookEdit left a changed notebook alone and how to retry with the current cell IDs."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_CELL_ID"
-->
The notebook was not changed by this call: it has changed since you last read it, so ${REQUESTED_CELL_ID} may now be another cell. Read the notebook again, then edit it in your next reply with the current cell IDs. To edit several cells in one reply, start with the last one.
