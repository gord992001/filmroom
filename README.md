# FILMROOM

Browser-local photo LUT editor. Traditional Chinese UI. Static HTML/CSS/JS, no dependencies or build step.

## Run

`python -m http.server 8000 --directory dist`

Open http://localhost:8000. A current WebGL 2 browser is required.

## Features

11 original Display P3 32³ LUTs, GPU trilinear interpolation, sRGB/P3 conversion, 0–100% strength, hold-to-compare, PNG export. Photos stay in the browser.

Mobile portrait keeps preview and strength on screen; the three-column filter list scrolls vertically. Landscape uses a side panel.

## Existing publication

https://filmroom-lut-20261031.speedyfig512.chatgpt.site/

The GitHub repository is a development handoff, not an automatic deployment connection. Do not create another Site or publish to GitHub Pages without a request. Existing Sites source remains in its separately managed source repository.

## Validation

`node --check dist/app.js`

Manually check portrait and landscape layouts, scrolling to all 11 filters, 0% matching the original, comparison release, image upload, and PNG download. Physical phone QA remains needed.

## LUT handling

`dist/luts.js` contains Base64-encoded little-endian float32 RGB data (32³ entries per LUT), in the order named in app.js. It is encoding, not encryption. The user explicitly chose to keep client-side LUT delivery. Do not claim LUT secrecy or move photo processing to a server without a request.
