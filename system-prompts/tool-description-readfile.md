<!--
name: "Tool Description: ReadFile"
description: "Tool description for reading files"
ccVersion: "2.1.350"
variables:
  - "HAS_READ_TOKEN_LIMIT_OVERRIDE"
  - "READ_TOKEN_LIMIT_FORMATTED"
  - "READ_FULL_FILE_GUIDANCE"
  - "MODEL_CAN_READ_PDF_FILES"
  - "IS_IMAGE_READ_SAFETY_SETTING_ENABLED"
-->
Reads a file from the local filesystem. You can access any file directly by using this tool.
Assume this tool is able to read all files on the machine. If the User provides a path to a file assume that path is valid. It is okay to read a file that does not exist; an error will be returned.

Usage:
- The file_path parameter must be an absolute path, not a relative path
${HAS_READ_TOKEN_LIMIT_OVERRIDE?`- By default, returns up to ${READ_TOKEN_LIMIT_FORMATTED} tokens a call, however many lines that is. A longer file comes as its first page, or as an error that says how to read it.`:`- By default, it reads up to 2000 lines starting from the beginning of the file`}
- When you already know which part of the file you need, only read that part. This can be important for larger files.
${READ_FULL_FILE_GUIDANCE}
- This tool allows Claude Code to read images (eg PNG, JPG, etc). When reading an image file the contents are presented visually as Claude Code is a multimodal LLM.${MODEL_CAN_READ_PDF_FILES?`
- This tool can read PDF files (.pdf). For large PDFs (more than 10 pages), provide the pages parameter to read specific page ranges (e.g., pages: "1-5"). Maximum 20 pages per request.`:""}
- This tool can read Jupyter notebooks (.ipynb files) and returns all cells with their outputs, combining code, text, and visualizations.
- This tool can only read files, not directories. To list files in a directory, use the registered shell tool.
- You will regularly be asked to read screenshots. If the user provides a path to a screenshot, ALWAYS use this tool to view the file at the path. This tool will work with all temporary file paths.
- If you read a file that exists but has empty contents you will receive a system reminder warning in place of file contents.
- Do NOT re-read a file you just edited to verify — Edit/Write would have errored if the change failed, and the harness tracks file state for you.${IS_IMAGE_READ_SAFETY_SETTING_ENABLED?`
- This session has a safety setting for images: an image that a tool refuses (it may say that image decoding is turned off) or that the API rejects is unsafe to parse here. Run no script or command on it: no opening, converting, resizing or OCR, whatever is installed. Say that it cannot be viewed and go on. An SVG may be read as text, and other images can still be read.`:""}
