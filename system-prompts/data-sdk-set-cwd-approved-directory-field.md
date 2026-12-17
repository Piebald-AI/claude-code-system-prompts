<!--
name: "Data: SDK set_cwd approved_directory field"
description: "Named SDK request field for the directory a host approved when the model initiated a move, separate from the existing rejection reasons."
ccVersion: "2.1.350"
-->
With by: 'model', the real path of the folder that the host approved for this move: a person was shown it and agreed, or the session's permission mode lets the move go unasked and the folder is trusted. Where the host keeps the project's configuration (capability set_cwd_approved_directory_v1), that configuration comes from the new folder if this equals the response's cwd, and stays where it was otherwise. What 'model' holds of the folder being left is held either way. No effect in any other session.
