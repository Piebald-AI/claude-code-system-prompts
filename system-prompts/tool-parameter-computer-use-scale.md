<!--
name: "Tool Parameter: Computer use scale"
description: "Sets screenshot or zoom image size while keeping coordinates in the full-resolution frame."
ccVersion: "2.1.350"
-->
For screenshot/zoom only. Scale factor in [0.1, 1] for the returned image; 1 (default) uses the full image token budget, 0.5 returns an image at half the width and height (~quarter of the tokens). Coordinates are ALWAYS in the full-resolution coordinate frame (reported with every scaled screenshot), never in the scaled image's own pixels.
