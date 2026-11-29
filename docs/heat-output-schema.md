# Heat indicators and output schema

We generated the seven files in `data/processed/` with
`python src/prepare_data.py`. Adding `--skip-heat` produces the original four
preliminary files for temperature alone. The read-only audit stops at checking
the data and leaves threshold fitting to the preparation run.

`config/heat_metrics.json` contains the heat settings, and
`config/source_metadata.json` records the source evidence.
Custom analyses can use `--heat-config path/to/settings.json --output-dir path/to/output`.
Outputs contain no run timestamp or absolute input paths. The report includes
the settings, metadata, software versions and file fingerprints. An analysis
with changed settings must use its own output directory to preserve earlier
results. Generated outputs are git-ignored in the working repository and
included in the submission copies.

## Daily table: daily_temperatures.csv

We kept the 16 preliminary columns in the order documented in
[preparation.md](preparation.md) and added the five heat fields at the end.

| Column | Type | Meaning |
|---|---|---|
| `tmax_threshold_c` | number | Fixed reference-percentile threshold for this city/calendar date |
| `tmin_threshold_c` | number | Corresponding Tmin threshold |
| `extreme_day` | nullable boolean | Tmax strictly exceeds its threshold |
| `extreme_night` | nullable boolean | Tmin strictly exceeds its threshold |
| `compound_extreme` | nullable boolean | Both temperatures exceed their thresholds on the same source date. Blank if either temperature is missing |

A date can have a threshold even when its temperature is missing. The CSV
stores results as `True` or `False` and leaves missing indicators blank.
Pandas nullable booleans preserve the difference between a blank entry and
`False` when the file is read back.

## Threshold table: heat_thresholds.csv

The table has one row per city and calendar date, including an interpolated
February 29. This gives 16 x 366 = 5,856 rows. The columns are `point_id`, `city`, `calendar_day` (MM-DD),
`threshold_is_interpolated`, `baseline_expected_samples`, `tmax_threshold_c`,
`tmax_baseline_samples`, `tmin_threshold_c`, `tmin_baseline_samples`.

For ordinary days, the default expected window size is 24 years x 5 days = 120
observations per variable. The actual counts show how many observations were
available. For February 29, we used the average of the February 28 and March 1
thresholds. We left its sample counts blank because no separate quantile was
fitted for that date.

## Annual table: city_year_heat.csv

The table has one row per city and year (384 rows). Counts cover observed days
only. The table reports percentages subject to the coverage rules below.

| Column group | Meaning |
|---|---|
| `point_id`, `city`, `year` | Identifiers |
| `expected_days`, `calendar_complete` | Full-year calendar length and whether all rows are included |
| `day_observed_days`, `night_observed_days`, `paired_days` | Nonmissing Tmax, Tmin and common-date denominators |
| `{day,night,paired}_missing_days` | Missing observations against the full year |
| `{day,night,paired}_max_monthly_missing` | Largest monthly missing count |
| `{day,night,paired}_coverage_fraction` | Observed denominator / expected days |
| `{day,night,paired}_year_eligible` | Complete calendar, at most 15 missing per year and at most 3 in every month |
| `extreme_day_count`, `extreme_night_count` | Counts using each variable's own observed dates |
| `extreme_day_pct`, `extreme_night_pct` | 100 x count / respective observed dates, blank if ineligible |
| `paired_extreme_day_count`, `paired_extreme_night_count` | Counts restricted to dates where both temperatures are observed |
| `paired_extreme_day_pct`, `paired_extreme_night_pct` | Comparable percentages using `paired_days`, blank if paired year is ineligible |
| `night_minus_day_pp` | Paired night percentage minus paired day percentage, in percentage points |
| `compound_count`, `compound_pct` | Same-source-date co-exceedance count and paired-date percentage |

`paired_observed_days` is an explicit alias of `paired_days`, provided alongside
the other coverage fields. If a year fails the coverage rule, the table keeps
the observed counts and leaves percentages and comparisons blank. Full-year
percentages require a complete calendar.

## Period table: city_period_comparison.csv

One row per city (16 rows). For `early` (2001-2005) and `late` (2020-2024),
fields give start/end year, eligibility, paired-day denominator, paired extreme
day/night counts, and their percentages. A period requires every configured
year to exist and pass the paired coverage rule.

For each period, we calculated percentages from the total observed event
count and total number of paired days across the period. `day_change_pp` and
`night_change_pp` are late minus early percentages. `night_minus_day_change_pp`
subtracts the daytime change from the nighttime change. A positive number
means the nighttime frequency increased more (or decreased less) over these
periods under this definition. We used the comparison to describe how frequency
changed. A causal interpretation would require a separate analysis. We left
out relative growth ratios because the early-period frequency can be zero.

## Existing files and validation

We kept the preliminary schema for `coverage_by_city_year.csv`. The JSON and
text reports also record the source-grid checks, heat configuration, output
dimensions, event and NA totals, and fingerprints for all five CSVs. Before
publishing, the script applies strict source checks and validates baseline
coverage, indicator boundaries, annual counts and the 0-100 percentage bounds.
If the heat stage fails, the new dataset is withheld. The report gives the
outcome of the latest run, even if CSVs from an earlier run are still present.
