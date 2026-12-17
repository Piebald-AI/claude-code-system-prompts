<!--
name: "Tool Description: ReadFile compact"
description: "Compact file-read tool description served to newer models — absolute path, default line cap, and image/PDF/notebook handling"
ccVersion: "2.1.350"
variables:
  - "HAS_READ_TOKEN_LIMIT_OVERRIDE"
  - "READ_TOKEN_LIMIT_FORMATTED"
  - "READ_FULL_FILE_GUIDANCE"
  - "MODEL_CAN_READ_PDF_FILES"
  - "IS_IMAGE_READ_SAFETY_SETTING_ENABLED"
-->
Reads a file from the local filesystem.

- `file_path` must be an absolute path.
${HAS_READ_TOKEN_LIMIT_OVERRIDE?`- By default, returns up to ${READ_TOKEN_LIMIT_FORMATTED} tokens a call, however many lines that is. A longer file comes as its first page, or as an error that says how to read it.`:`- Reads up to 2000 lines by default.`}
- When you already know which part of the file you need, only read that part. This can be important for larger files.
${READ_FULL_FILE_GUIDANCE}
- Reads images (PNG, JPG, …) and presents them visually.${MODEL_CAN_READ_PDF_FILES?` Reads PDFs via the \`pages\` parameter (e.g. "1-5", max 20 pages/request; not needed up to 10 pages).`:""} Reads Jupyter notebooks (.ipynb) as cells with outputs.
- Reading a directory, a missing file, or an empty file returns an error or system reminder rather than content.
- Do NOT re-read a file you just edited to verify — Edit/Write would have errored if the change failed, and the harness tracks file state for you.${IS_IMAGE_READ_SAFETY_SETTING_ENABLED?`
- This session has a safety setting for images: an image that a tool refuses (it may say that image decoding is turned off) or that the API rejects is unsafe to parse here. Run no script or command on it: no opening, converting, resizing or OCR, whatever is installed. Say that it cannot be viewed and go on. An SVG may be read as text, and other images can still be read.`:""}
