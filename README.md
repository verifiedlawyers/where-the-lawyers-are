---
license: cc-by-4.0
pretty_name: "Verified Lawyers: where the lawyers are"
language: [en]
tags: [law, access-to-justice, legal-services, counties, united-states]
size_categories: [10K<n<100K]
configs:
- config_name: counties
  data_files: where-the-lawyers-are/counties.csv
- config_name: states
  data_files: where-the-lawyers-are/states.csv
---
# Where the lawyers are: law firm offices by US county and practice

Release 2026-12-09. From [Verified Lawyers](https://verifiedlawyers.org/), an independent index of law firms by state, practice and county.

For every county in the 34 states these tables cover, and for each kind of law: whether a firm that says it focuses on that work has an office in the county, whether only other firms do, or whether we found none; the county's 2020 population; people per focused firm; and the straight-line distance to the nearest focused office.

In this release, 1,404 of 2,512 counties had no office of a firm whose own website says it focuses on wills, trusts and probate.

The full report, with maps for each state: https://verifiedlawyers.org/where-the-lawyers-are/
Every firm, office and county in the directory (81,198 firm records, 35 states), with field notes: https://verifiedlawyers.org/data/

## Files
| File | One row per |
|---|---|
| `where-the-lawyers-are/counties.csv` | county and practice |
| `where-the-lawyers-are/states.csv` | state and practice |
| `coverage.json` | state and practice: records, websites read, counties with a local firm |

## How it was counted
A county has a focused firm when at least one firm whose own website says it focuses on the practice has an office there, placed by the office's street address. "Only other firms" means no focused firm has an office there but at least one firm whose website says it handles the work does. People: U.S. Census Bureau, 2020 Census Redistricting Data (P.L. 94-171). Distance: straight-line miles from the county's Census internal point to the nearest office of a focused firm in the same state; roads are longer, and firms across a state line are not counted yet.

Limits: these count firms with an office, not individual lawyers. A firm that works remotely, or one whose website could not be read, is not counted in a county. It is a count of offices, not a judgment of any firm, and not legal advice. Method in full: https://verifiedlawyers.org/where-the-lawyers-are/#method

## License and credit
CC BY 4.0. Credit line: Verified Lawyers, verifiedlawyers.org, CC BY 4.0.
Corrections: https://verifiedlawyers.org/corrections/

This copy is refreshed from the site's releases. The site is the source of record; if a number here and on the site differ, the site is current.
