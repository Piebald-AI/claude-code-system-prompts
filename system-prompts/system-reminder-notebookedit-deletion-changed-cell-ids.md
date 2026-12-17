<!--
name: "System Reminder: NotebookEdit deletion changed cell IDs"
description: "Tells the assistant to reread the notebook after an edit changes the IDs of later cells."
ccVersion: "2.1.350"
variables:
  - "CELL_ID"
-->
Deleted cell ${CELL_ID} (the cells after it have new IDs: read the notebook again before you edit one of them)
