# Coastline | South Florida Market Intelligence

A Quarto website exploring income, age, population, households, renter-occupied housing, and home values across Census block groups in Miami-Dade, Broward, and Palm Beach counties. Its story-led navigation combines demographic comparisons, an interactive boundary map, regional economic analysis, and a linked filter/chart/table explorer.

The data are 2024 American Community Survey 5-year estimates covering 2020–2024. The current download has 3,589 block groups; 344 rows lack a median home-value estimate. Rows missing median household income or median age are excluded. Each row represents an area, not an individual or household, and these data do not measure insurance coverage or buying behavior. The project files omit ACS margins of error.

## Project files

- `index.qmd`: home page with computed dataset metrics and an interactive income/home-value comparison.
- `demographics.qmd`: age distributions, age/income comparison, and county housing summaries (Meet the Market).
- `geography.qmd`: interactive map of income, age, and home value (Location Matters).
- `story.qmd`: county income distributions and interactive economic comparisons (Follow the Money).
- `explore.qmd`: linked client-side filters, plot, and data table (Market Intelligence).
- `about.qmd`: author and source information.
- `presentation-notes.md`: presentation aid kept out of the website; Quarto renders only `*.qmd` files. It remains part of the source repository unless you choose not to stage it.
- `data/south-florida-block-groups.csv`: ACS estimates.
- `data/south-florida-block-groups.geojson`: generalized 2024 Census block-group boundaries for the map.

## Set up and render

Run R commands in the R console and shell commands in the VS Code Terminal.

1. Install the R packages:

   ```r
   install.packages(c("tidycensus", "tidyverse", "plotly", "crosstalk", "DT", "sf", "tigris", "leaflet"))
   ```

   Quarto is a separate command-line application, not an R package. Check that it is installed with `quarto --version`.

2. Get a Census API key from the [Census Bureau](https://api.census.gov/data/key_signup.html). In the R console, store it in your user-level `.Renviron` file:

   ```r
   invisible(tidycensus::census_api_key("YOUR_CENSUS_KEY", install = TRUE, overwrite = TRUE))
   ```

   Replace the placeholder locally; never put the actual key in a project file or commit it. Restart R after setting the key.

3. From the project root, download the ACS estimates and generalized 2024 Census boundaries:

   ```sh
   Rscript download.R
   ```

   The cleaned CSV and map GeoJSON are saved under `data/`.

4. Render the website. Rendering uses the bundled data and does not require the API key:

   ```sh
   quarto render
   ```

   The site is built under `_site/`. Map tiles use CartoDB Dark Matter and require an internet connection in the browser.

## Commit and publish

The configured project name is `south-florida-insurance`. This checkout currently points to `mintylettuce/final`; rename that GitHub repository (or create a public repository with the configured name) before publishing so the repository link and Pages URL match. Then update the remote and publish:

```sh
git remote set-url origin https://github.com/mintylettuce/south-florida-insurance.git
git add .gitignore README.md _quarto.yml download.R index.qmd explore.qmd story.qmd geography.qmd demographics.qmd about.qmd styles.css presentation-notes.md data/south-florida-block-groups.csv data/south-florida-block-groups.geojson
git commit -m "Build South Florida insurance market analysis website"
git push -u origin HEAD
quarto publish gh-pages
```

After the repository rename and Pages deployment, the site URL will be `https://mintylettuce.github.io/south-florida-insurance/`.
