# IBIS: Individual Birding Impact Score

IBIS, the **Individual Birding Impact Score**, is a marginal-contribution index for collective birding events such as eBird Global Big Day.

For a given day or period, IBIS measures an observer's contribution to the collective eBird list, accounting for shared checklists. It counts taxa reported by the observer that were not reported by any other independent birding unit.

In words:

> An observer's IBIS is the number of taxa that were reported by that observer and by no other independent birding unit during the selected period and region.

The index is intended to highlight complementary birding effort: observers who add taxa that would otherwise be missing from the collective list.

## Shared checklists

Shared eBird checklists require special treatment. Several observers may be part of the same group, but not every observer necessarily reports every taxon.

IBIS therefore uses two steps:

1. A shared checklist group (`GROUP IDENTIFIER`) is treated as one independent **birding unit** when deciding whether a taxon was unique. Records without a group identifier are assigned to the individual observer (`OBSERVER ID`).
2. Credit is assigned only to the individual observers who personally reported that taxon.

Thus, if a shared group is the only birding unit to report a species, only the observers in that group who actually reported the species receive IBIS credit for it. More than one observer can receive credit for the same species. Consequently, the sum of individual IBIS scores need not equal the number of distinct taxa reported by only one birding unit.

## Example output

To illustrate the output of the function, this repository includes example CSV files in the `examples` folder.

The file `ibis_positive_IL_May2026.csv` shows observer-level IBIS results for Israel Global Big Day May 2026, including only observers with positive IBIS.

This file is one of the outputs of `calculate_ibis()`. The original eBird data files are not included in this repository.

## Installation

This repository provides the R function `calculate_ibis()` for calculating observer-level IBIS from eBird Basic Dataset (EBD) records, rather than a full R package.

Clone or download the repository, then source the function:

```r
source("R/calculate_ibis.R")
```

Required R packages:

```r
install.packages(c("readr", "dplyr", "tidyr"))
```

## Basic use

```r
library(readr)
library(dplyr)
library(tidyr)

source("R/calculate_ibis.R")

ebd <- read_tsv(
  "path/to/ebd_file.txt",
  show_col_types = FALSE,
  guess_max = 100000
)

ibis_results <- calculate_ibis(
  ebd = ebd,
  date = "2026-04-09"
)

ibis_results$ibis_by_observer
ibis_results$observer_marginal_taxa
```

Replace the example date with the date of interest. A vector of dates can also be supplied; use `date = NULL` to analyze all dates in the input data.

For large eBird files, it is recommended to filter the file before reading it fully into R. The [`auk`](https://cornelllabofornithology.github.io/auk/) package is designed for this purpose and can filter large eBird Basic Dataset files by date before import.

For example (install `auk` first if needed):

```r
library(auk)
library(readr)

ebd_file <- "path/to/ebd_file.txt"
filtered_file <- "ebd_selected_date.txt"

auk_ebd(ebd_file) %>%
  auk_date(date = "2026-04-09") %>%
  auk_filter(file = filtered_file, overwrite = TRUE)

ebd <- read_tsv(
  filtered_file,
  show_col_types = FALSE,
  guess_max = 100000
)

ibis_results <- calculate_ibis(
  ebd = ebd,
  date = NULL
)
```

Here `date = NULL` is used in `calculate_ibis()` because the file has already been filtered to the desired date by `auk`.

## Output

The function returns a list with four objects:

* `ibis_by_observer`: one row per observer, including the IBIS score and the list of marginal taxa.
* `observer_marginal_taxa`: long-format table of observer-taxon marginal contributions.
* `filtered_ebd`: the eBird records used after filtering.
* `unique_taxa_by_unit`: taxa that were reported by only one independent birding unit.

## Choosing the taxon column

By default, IBIS uses eBird common names:

```r
taxon_var = "COMMON NAME"
```

To use scientific names instead:

```r
ibis_results <- calculate_ibis(
  ebd = ebd,
  date = "2026-04-09",
  taxon_var = "SCIENTIFIC NAME"
)
```

## Taxonomic categories

By default (`species_only = TRUE`), IBIS is calculated at the species level. The function retains records in the following eBird taxonomic categories:

| Category | Default treatment |
|---|---|
| `species` | Included |
| `issf` | Included as parent species |
| `intergrade` | Included as parent species |
| `domestic` | Excluded, except for Rock Pigeon and Muscovy Duck |
| `form` | Excluded |
| `hybrid` | Excluded |
| `slash` | Excluded |
| `spuh` | Excluded |

Domestic records of Rock Pigeon and Muscovy Duck are included, subject to the exotic-code filter. This follows eBird's treatment of established feral populations of these two species. All other domestic taxa are excluded by default.

The category filter is:

```r
CATEGORY %in% c("species", "issf", "intergrade")
```

The function assumes that `COMMON NAME` and `SCIENTIFIC NAME` contain the parent species names for `issf` and `intergrade` records, as in the EBD data used to develop the function. Records with the same taxon identifier are treated as the same species, regardless of whether they were reported at the species or subspecies level. This avoids both overlooking subspecific records and counting subspecies as separate species. If the input data use subspecies-specific names, these should first be mapped to their parent species.

All `form` and `domestic` records are excluded by default, even if some would qualify for inclusion in official eBird species counts. Consequently, the number of species used for IBIS may differ from the official eBird species count.

To disable filtering by taxonomic category, use:

```r
ibis_results <- calculate_ibis(
  ebd = ebd,
  date = "2026-04-09",
  species_only = FALSE
)
```

With `species_only = FALSE`, no filtering by `CATEGORY` is applied. In both modes, taxa are identified by `taxon_var`: records sharing the same identifier are treated as the same taxon, irrespective of their category. Thus, disabling the category filter does not necessarily count subspecies separately. The exotic-code filter still applies independently.

## Choosing states or regions

By default, all regions in the input data are used:

```r
region = "all"
```

To restrict the analysis to one state or region:

```r
ibis_results <- calculate_ibis(
  ebd = ebd,
  date = "2026-04-09",
  region = "Haifa",
  region_var = "STATE"
)
```

To use several states or regions:

```r
ibis_results <- calculate_ibis(
  ebd = ebd,
  date = "2026-04-09",
  region = c("Haifa", "Tel-Aviv"),
  region_var = "STATE"
)
```

The appropriate region column may vary by eBird file. Use:

```r
names(ebd)
```

to inspect the available columns.

## Filtering by hotspot, region, or polygon before calculating IBIS

The function is designed to work on any already-filtered eBird data frame. This makes it flexible.

eBird files include variables that can be used to filter observations before calculating IBIS, including regional identifiers, hotspot/locality identifiers, longitude, and latitude.

For example, to analyze one hotspot:

```r
hotspot_ebd <- ebd %>%
  filter(`LOCALITY ID` == "L62761474")

ibis_results <- calculate_ibis(
  ebd = hotspot_ebd
)
```


To analyze a self-selected geographic area, filter by longitude and latitude before running the function:

```r
area_ebd <- ebd %>%
  filter(
    LONGITUDE >= 34.7,
    LONGITUDE <= 35.0,
    LATITUDE >= 31.6,
    LATITUDE <= 31.9
  )

ibis_results <- calculate_ibis(
  ebd = area_ebd,
  date = "2026-04-09"
)
```

For precise polygon filtering, users can use spatial packages such as `sf` to select records inside a polygon before applying `calculate_ibis()`.

## Exotic and introduced taxa

By default, `calculate_ibis()` includes native taxa and naturalized taxa only.

In eBird, the column `EXOTIC CODE` indicates whether a taxon is native or introduced:

| `EXOTIC CODE` | Meaning |
|---|---|
| blank or missing | Native |
| `N` | Naturalized |
| `P` | Provisional |
| `X` | Escapee |

The default setting is Native + Naturalized:

```r
exotic_codes = c("", "N")
```

To include provisional taxa as well, use `exotic_codes = c("", "N", "P")`. To disable filtering by exotic code entirely, use `exotic_codes = NULL`.

## `NOTE`: 
The total number of species used in the IBIS calculation may differ from the official eBird species count because of differences in taxonomic and exotic-status filtering, the exclusion of sensitive species from publicly available EBD data, and updates to observations after the EBD release.
