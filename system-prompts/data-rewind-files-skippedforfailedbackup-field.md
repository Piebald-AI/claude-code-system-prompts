<!--
name: "Data: Rewind files skippedForFailedBackup field"
description: "The rewind schema's skippedLinks description points to this name. The rewind result returns the field from restore.skippedForFailedBackup in body 161454 on .349 and 161444 on .350."
ccVersion: "2.1.350"
-->
Count of files the rewind leaves as they are because a backup failed: each file whose backup failed at the checkpoint, every file created since such a failure (it may hold text moved out of one), and each file edited since that could not be backed up at all. A real rewind also counts them in skippedLinks. A dryRun reports the count too, and leaves these files out of filesChanged. Absent when there are none.
