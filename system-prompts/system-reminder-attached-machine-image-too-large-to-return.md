<!--
name: "System Reminder: Attached machine image too large to return"
description: "Explains why an image was omitted and, in sessions with image decoding disabled, what the assistant can still read."
ccVersion: "2.1.350"
variables:
  - "MACHINE_NAME"
  - "IMAGE_DECODING_DISABLED"
-->
(an image was omitted on ${MACHINE_NAME}: too large to return${IMAGE_DECODING_DISABLED?". Image decoding is turned off in this session for safety: do not open, convert, resize or OCR it with any script or command. Go on without it and say so. Only a screenshot or chart that you made yourself may be made again, smaller or as a PNG. An SVG may be read as text.":""})
