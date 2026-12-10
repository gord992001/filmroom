# FILMROOM

FILMROOM 是一間在瀏覽器裡使用的底片調色室。匯入照片後，可以試用不同 LUT、調整強度、比對原圖並匯出 PNG。照片在瀏覽器本機處理。

[開啟調色室](https://gord992001.github.io/filmroom-pages/)

Browser-local photo LUT editor. Traditional Chinese UI. Static HTML/CSS/JS, no dependencies or build step.

## Run

`python -m http.server 8000 --directory dist`

Open http://localhost:8000. A current WebGL 2 browser is required.

## Features

23 looks: 11 original Display P3 32³ Fujifilm LUTs and 12 experimental Sony Creative Looks, GPU trilinear interpolation, sRGB/P3 conversion, 0–100% strength, hold-to-compare, PNG export. Photos stay in the browser.

Mobile portrait keeps preview and strength on screen; the three-column filter list scrolls vertically. Landscape uses a side panel.

## Existing publication

https://filmroom-lut-20261031.speedyfig512.chatgpt.site/

The GitHub repository is a development handoff, not an automatic deployment connection. Do not create another Site or publish to GitHub Pages without a request. Existing Sites source remains in its separately managed source repository.

## Validation

`node --check dist/app.js`

Manually check portrait and landscape layouts, scrolling to all filters in both categories, 0% matching the original, comparison release, image upload, and PNG download. Physical phone QA remains needed.

## LUT handling

`dist/luts.js` contains Base64-encoded little-endian float32 RGB data (32³ entries per LUT), in the order named in app.js. It is encoding, not encryption. The user explicitly chose to keep client-side LUT delivery. Do not claim LUT secrecy or move photo processing to a server without a request.

## Latest handoff

Read [HANDOFF.md](HANDOFF.md) for the Sony integration, validation, known limits and publishing workflow. Sony source and MIT notice: dist/sony-notice.html and dist/sony/LICENSE.txt.
