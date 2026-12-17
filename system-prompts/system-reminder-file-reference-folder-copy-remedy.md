<!--
name: "System Reminder: File reference folder copy remedy"
description: "Explains why a folder's files can't be sent by reference and when a copy from another folder may work."
ccVersion: "2.1.350"
variables:
  - "SOURCE_FOLDER"
  - "COPY_DESTINATIONS"
-->
Nothing was sent because files under ${SOURCE_FOLDER} can't be sent by reference. ${SOURCE_FOLDER === "/tmp" ? `A file that you made can be sent from ${COPY_DESTINATIONS}, if nothing else refuses it.` : `Files in ${COPY_DESTINATIONS} can, if nothing else refuses them.`}
