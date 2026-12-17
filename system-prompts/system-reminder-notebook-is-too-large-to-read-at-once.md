<!--
name: "System Reminder: Notebook is too large to read at once"
description: "Gives the notebook size and cell count, then explains how to page through cells or use the available shell."
ccVersion: "2.1.350"
variables:
  - "NOTEBOOK_SIZE"
  - "NOTEBOOK_SIZE_LIMIT"
  - "CELL_COUNT"
  - "SHELL_READ_GUIDANCE"
-->
Notebook content (${NOTEBOOK_SIZE}) exceeds maximum allowed size (${NOTEBOOK_SIZE_LIMIT}). It has ${CELL_COUNT} cells. To read some of them, set offset to the first cell you want, counting from 1, and limit to how many cells. ${SHELL_READ_GUIDANCE}
