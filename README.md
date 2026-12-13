# Framecut

A minimal, browser-only video-to-JPG tool. Select or drop a video, sample a fixed number of frames across its duration or choose frames per second, and save individual JPGs or a ZIP.

## Run locally

Open `index.html` in a modern browser. No dependencies or build step. For GitHub Pages, publish the root of the default branch.

## Notes

- Files never leave the browser. There is no backend, analytics, or CDN.
- Video codec support depends on the browser. H.264 MP4 and WebM are good starting points.
- Rate sampling is time-based, not a frame-accurate decoder, so a rate higher than the source can repeat frames.
- Each batch is limited to 300 frames or 192 MB of encoded JPG data, whichever comes first.
