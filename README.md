# MMR vaccination in Ventura County kindergartens

R scripts from a six-person university research project, fall 2023. We looked at where Ventura
County's unvaccinated kindergartners are, and which census variables go with them.

The paper has the full write-up:
[Vaccine Hesitancy in Ventura County (PDF)](https://arios37.github.io/Vaccine_Hesitancy_Research_Paper.pdf)

## What we found

- **Coverage was high.** 97.55% of kindergartners at 128 public schools were vaccinated in the 2018-19
  school year.
- **It wasn't high everywhere.** Averaging school rates, Somis (91.50%), Thousand Oaks (92.50%), Ojai
  (93.75%) and Ventura (93.82%) fell below the 95% target for herd immunity. Counting students
  instead, Ventura is above it at 95.6%.
- **More doctoral degrees went with more unvaccinated kids.** Bachelor's degrees pointed the same way,
  but that link is weak once you allow for testing nine variables.

## How

- School records for 128 public kindergartens, joined to census data for 107 tracts
- Maps by school, city and tract, with a hot-spot map of unvaccinated counts
- A regression of unvaccinated counts on each census variable, one at a time

## Read this before you lean on it

- **These are averages by neighborhood.** They say nothing about what any one family did.
- **Nine variables were tested one at a time.** Nothing adjusts for the others or for running nine tests.
- **The regression uses counts, not rates.** It doesn't adjust for enrollment, so bigger tracts can
  drive it.
- **It's one school year.** Counts of unvaccinated kids are small, so city rates move a lot.
- **2019 is before the pandemic.** Don't read it as today's picture.

## The files

| File | What it is |
|---|---|
| `draft.R` | Kindergarten rates by city, with tables and bar charts |
| `tablescode.R` | Joins, city tables and school maps |
| `syncedmaps.R` | Side-by-side cluster map and heat map |
| `VaccineProject.RData` | The saved R workspace from the project, about 25 MB |

These are working scripts, not a package. They read spreadsheets and shapefiles from our own
computers, so they won't run from a fresh copy. The repo has no script for the
regression, the hot-spot map or the census maps.

Packages: tidyverse, sf, leaflet, leafsync, tidycensus, GeoWeightedModel, gt, plotly, Shiny.
