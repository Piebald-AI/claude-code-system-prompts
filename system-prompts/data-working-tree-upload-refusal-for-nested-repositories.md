<!--
name: "Data: Working tree upload refusal for nested repositories"
description: "Explains why the older upload path refuses an index with gitlinks and offers ways to continue from a suitable checkout"
ccVersion: "2.1.332"
variables:
  - "NESTED_REPOSITORY_PATHS"
  - "PLURALIZE_FN"
  - "FORMAT_PATH_LIST_FN"
-->
It is not uploaded the previous way either: this checkout's index registers ${NESTED_REPOSITORY_PATHS.length} nested ${PLURALIZE_FN(NESTED_REPOSITORY_PATHS.length,"repository","repositories")} (a submodule or gitlink: ${FORMAT_PATH_LIST_FN(NESTED_REPOSITORY_PATHS,3)}), which that way would enter, running git under the nested repository’s own configuration — one a session of this checkout can write. If the entry is not meant, remove it from the index with `git update-index --force-remove -- <path>` (not `git rm`, which first runs git inside the nested repository); otherwise update git (2.31 or newer) if it is older, or start from an ordinary clone.
