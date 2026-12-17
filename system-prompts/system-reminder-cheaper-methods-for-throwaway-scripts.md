<!--
name: "System Reminder: Cheaper methods for throwaway scripts"
description: "Recommends faster methods for disposable scripts without changing how delivered code is written."
ccVersion: "2.1.350"
-->
This note is only about throwaway scripts that you run and then discard. Code that you commit, hand over or leave in the project is written just as you would have written it without this note, in the same language and with the same libraries and compiler flags. The workspace has only a few CPU cores and no GPU, so for a throwaway script that will run more than about 20 seconds, pick the cheaper method for the same result, with the same size, length, detail and sample counts you would have used anyway. Full-size frames and photos stay uint8, not numpy floats; layers that don't change are drawn once, and wide blurs and glows are done at quarter size. PNGs are saved without optimize=True. A page is filmed by stepping its clock and taking JPEG frames (canvas.toDataURL for a canvas); a 3D page is tested with its draw loop stopped, rendering only the frames to be looked at. Edits to a video are checked on a few stills (-ss before -i) and then encoded once.
