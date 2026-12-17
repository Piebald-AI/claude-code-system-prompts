<!--
name: "Tool Description: Artifact type file-backed content detection guidance"
description: "Directs the agent to inspect an Artifact type index before writing, determine whether its content is file-backed, read every file being changed, and republish changed copies safely"
ccVersion: "2.1.350"
variables:
  - "HAS_VERIFIED_INLINE_ARTIFACT_TYPE_INSTRUCTIONS"
  - "USES_SEPARATE_ARTIFACT_FILE_ACTIONS"
  - "ARTIFACT_TYPE_INDEX_FILENAME"
  - "ARTIFACT_URL_JSON"
-->
${HAS_VERIFIED_INLINE_ARTIFACT_TYPE_INSTRUCTIONS?`Its type's instructions (below) name a type whose content may live in the Artifact's own files under \`project/\` rather than its store. Whether this Artifact's does`:`It declares a shared store and carries an instructions file (below; found on it, not verified as the type's) naming a type whose content would live in the Artifact's own files under \`project/\`. Whether this Artifact's content does`} is for those instructions to say: list its files (${USES_SEPARATE_ARTIFACT_FILE_ACTIONS?`list_files action`:`list action with \`scope: "files"\``}) and read `${ARTIFACT_TYPE_INDEX_FILENAME}` if it is among them before writing anything; if it is files, read each one you will change (${USES_SEPARATE_ARTIFACT_FILE_ACTIONS?`read_file action`:`read action with a file \`path\``}) and save each changed copy at its listed path under one folder in the working directory or your scratchpad directory, then publish with `url`: ${ARTIFACT_URL_JSON}, `root`: that folder, `file_path`: the absolute path of one changed copy (not relative to `root`), and any other changed copies in `files` by their listed paths, so each is served at its listed path
