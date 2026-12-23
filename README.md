# ivanrxiao.github.io

Personal academic website of Runhua (Ivan) Xiao: https://ivanrxiao.github.io (Chinese version: https://ivanrxiao.github.io/zh/)

The site is two static pages with no build step. index.html is the English page and zh/index.html is the Chinese page; each has its styles and scripts inline, and a link in the top bar switches between them. When the content changes, update both pages. photo.jpg is the portrait, and Runhua_Xiao_CV.pdf is the CV linked from both pages. img/ holds the maps adapted from published papers, each credited on the page, and fonts/ holds the Overpass typeface with its SIL Open Font License. The .nojekyll file tells GitHub Pages to serve these files as they are.

The zooming map on each page shows real geography at three scales: downtown Los Angeles, the Los Angeles basin, and California within the western United States. It is stored inline in each page as SVG. The streets, building outlines, freeways, major roads, and rivers of the first two scales come from OpenStreetMap (© OpenStreetMap contributors, Open Database License). City boundaries and the coastline of the Los Angeles basin come from the US Census Bureau cartographic boundary files (2021), with Natural Earth for San Pedro Bay. The regional map comes from Natural Earth, with the California outline from the Census files.

To update the site, replace a file and commit to the main branch. GitHub Pages republishes it within a few minutes.
