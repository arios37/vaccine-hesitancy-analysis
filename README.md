# MMR vaccination in Ventura County kindergartens

R scripts from a six-person university research project, fall 2023. We looked at where Ventura
County's unvaccinated kindergartners are, and which census variables go with them.

The paper has the full write-up:
[Vaccine Hesitancy in Ventura County (PDF)](https://arios37.github.io/Vaccine_Hesitancy_Research_Paper.pdf)

## What we found

- **Coverage was high.** The average rate across 128 public kindergartens was 97.55% in 2019.
- **It wasn't high everywhere.** Somis (91.50%), Thousand Oaks (92.50%), Ojai (93.75%) and Ventura
  (93.82%) fell below the 95% target for herd immunity.
- **More degrees went with more unvaccinated kids.** Census tracts with more bachelor's and doctoral
  degrees had more unvaccinated kindergartners. Income showed no clear link.

## How

- School records for 128 public kindergartens, joined to census data for 107 tracts
- Maps by school, city and tract, with a hot-spot map of unvaccinated counts
- A regression of unvaccinated counts on each census variable, one at a time

## Read this before you lean on it

- **These are averages by neighborhood.** They say nothing about what any one family did.
- **Nine variables were tested one at a time.** Nothing adjusts for the others or for running nine tests.
- **It's one school year.** Counts of unvaccinated kids are small, so city rates move a lot.
- **2019 is before the pandemic.** Don't read it as today's picture.

## The files

| File | What it is |
|---|---|
| `draft.R` | Kindergarten rates by city, with tables and bar charts |
| `tablescode.R` | Joins, city tables, and the school and census maps |
| `syncedmaps.R` | Side-by-side cluster map and heat map |
| `VaccineProject.RData` | The saved R workspace from the project, about 25 MB |

These are working scripts, not a package. They read spreadsheets and shapefiles from our own
computers, so they won't run from a fresh copy. The regression was run in an app, so there is no
script for it here.

Packages: tidyverse, sf, leaflet, leafsync, tidycensus, GeoWeightedModel, gt, plotly, Shiny.
