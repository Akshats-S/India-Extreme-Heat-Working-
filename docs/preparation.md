# Data preparation and heat workflow

This page records how we prepared and checked the two raw files. The heat
measurements and research variables are described in [methodology.md](methodology.md) and [heat-output-schema.md](heat-output-schema.md).

## Running the workflow

We tested the workflow with Python 3.12.10. It requires Python 3.11 or newer.
These are the commands we used from the repository root.

```bash
python -m pip install -r requirements.txt
python src/prepare_data.py
```

The preparation command checks both raw files, builds and validates the
merged panel, fits the fixed seasonal thresholds and writes all seven outputs.
The same command with `--skip-heat` runs the original temperature-only workflow.
All preparation takes place in the script, so we did not need to edit a
spreadsheet. The repository and assessment packages include the two original CSVs. Both packages passed tests from a clean staging directory
and reproduced the outputs after extraction.

Defaults are relative to the script's repository, so the command also works
when called by its absolute path from another directory. The following example
shows how the input, configuration and output paths can be supplied explicitly.

```bash
python src/prepare_data.py /path/to/fileA.csv /path/to/fileB.csv --cities config/cities.geojson --config config/preparation.json --output-dir data/processed
```

The command requires exactly two input files and identifies each variable from
its `tmax` or `tmin` column header. The files can be supplied in either order.

We used the following commands for the read-only audit and automated tests.

```bash
python src/audit_raw_data.py
python -W error -m unittest discover -s tests -v
```

The audit prints JSON to the console. Auditing and preparation use the same
validation functions. The tests use synthetic city data and heat calculations
with known results. They skip the real-data checks if either original CSV is
unavailable.

## How we prepared the data

1. We kept the study dates, coordinate tolerance, allowed missing records and
   optional temperature screening limits in `config/preparation.json`. The
   order of features in the GeoJSON gives each point its `point_id`, starting
   at 0. City names must be unique and each Point must have valid longitude
   and latitude coordinates.
2. Before converting any values, the script reads the CSV fields as text and
   checks the record widths and exact seven-column schemas. It rejects
   duplicate headers, malformed records, empty files, ambiguous variables and
   files with extra or missing columns.
3. For the join, we renamed the source `time` field to `date`. The script
   checks that dates are valid calendar dates in exactly `YYYY-MM-DD` format
   and that IDs are integer-valued and belong to the city file. Dates outside
   the study period and duplicate `(point_id, date)` keys fail before joining.
4. The script reads temperatures and coordinates as numbers. A blank
   temperature or any case variation of `NA`, `NaN`, `null`, `none` or
   `N/A` is treated as missing. That is an error if the source row exists.
   Other nonnumeric tokens, infinity and missing or nonfinite coordinates also
   fail. Undocumented numeric sentinels such as -999 are left as numeric
   values during parsing.
5. We kept the grid cell coordinates supplied in each export. The script
   checks that the city-point coordinates agree with the GeoJSON within the
   configured tolerance (0.000001 degrees by default), that the grid coordinates
   are within geographic bounds and that each point uses the same exported cell
   throughout each file. The workflow keeps the existing city-to-grid assignment.
6. We built the panel around a complete calendar for each configured city,
   including leap days. The GeoJSON supplies the city names and canonical
   coordinates, and each temperature file joins one-to-one on
   `(point_id, date)`. Tmax and Tmin keep separate cell columns. If a source
   row is absent, its temperature and cell fields stay blank and its missing
   flags are set. The city coordinates still come from the GeoJSON, which also
   supplies the output coordinates when the source differs within tolerance.
7. The report counts dates found in both files, in just the Tmax or Tmin file,
   or in neither. When both source rows are present, their grid coordinates
   must agree and Tmin cannot exceed Tmax. The merged panel must have the
   expected row count and unique city/date and point/date combinations.
8. The full calendar also helps find missing records, including cases where a
   city is missing entirely. Only the explicitly allowed missing keys appear
   as warnings. Other missing keys or missing temperatures in rows that exist
   fail validation. Guwahati on 2005-06-26 is allowed by default, and the script
   checks for it in each file. If a corrected file includes the observation,
   the script accepts it and reports it as present.
9. We summarized coverage and missing values by city and year. The daily table
   is sorted by `point_id` and then `date`, with fixed column order, uniform
   dates and 17 significant digits for numeric values. The workflow carries the
   temperatures through without rounding, imputation, averaging, interpolation,
   outlier deletion or unit conversion.
10. In the default run, the script checks the source metadata and grid, fits
    the thresholds, adds the nullable indicators and builds the annual and
    period summaries described in [methodology.md](methodology.md). The CSVs
    and JSON/text reports are published only after validation. With `--skip-heat`,
    the script publishes the preliminary outputs. The report records SHA-256
    fingerprints for the source, configuration and city files, as well as the
    software versions, settings and dataset fingerprint. The outputs omit run
    timestamps and absolute input paths so that repeating a run with unchanged
    inputs in the same environment produces identical bytes.

## Failure policy and quality-control bounds

Exit status 0 means preparation passed (possibly with disclosed warnings).
Status 1 means validation or file processing failed. Status 2 covers argument
or output-path/report-writing errors. Validation failure writes a diagnostic
report without publishing a new dataset. Any previous CSVs stay in place, so
the latest report's `status` and `dataset_published` show whether the most recent
run published them.
The pipeline replaces each output atomically to prevent partially written files.
That guarantee applies to individual files.

Writing into the repository's raw-data directory, or overwriting an input or
configuration through an output-name collision, is blocked. Raw files are
never edited by preparation.

We used the IMD product documentation to interpret the values as Celsius. The
default screening range of -90 to 60 degrees Celsius, inclusive, catches broad
data errors. A value within that range can still be implausible for its location.
The configuration or the `--temperature-min` and `--temperature-max` flags can
change the range. The final heat workflow also rejects IMD's documented 99.9
missing sentinel and checks for the nearest documented grid nodes. These checks
are separate from the percentile-based heat measures. We kept the source dates
as supplied because the exact time window for each date is unverified. The
source evidence and limitations are recorded in [source-metadata.md](source-metadata.md).

## Output files and schema

The four shared/preliminary files below go into `data/processed/` and are
git-ignored in the working repository and committed in submission copies.
The default workflow adds the three heat tables documented in
[heat-output-schema.md](heat-output-schema.md), and appends five daily columns.
`--skip-heat` produces only the four preliminary files.

| File | Contents |
|---|---|
| `daily_temperatures.csv` | Full city-day panel described below |
| `coverage_by_city_year.csv` | Expected days, observed values, missing records/values, and complete pairs for each city-year |
| `validation_report.json` | Machine-readable status, errors/warnings with examples, input fingerprints, merge counts, coverage totals and output schema/fingerprint |
| `validation_report.txt` | Short readable validation summary |

| Daily column(s) | Logical type | Meaning |
|---|---|---|
| `point_id` | integer | Index in the GeoJSON feature order |
| `city` | string | City name from GeoJSON |
| `date` | ISO date string | Calendar date, renamed from `time` |
| `lat`, `lon` | number | Canonical city-point latitude and longitude |
| `tmax_cell_lat`, `tmax_cell_lon` | nullable number | Original Tmax cell metadata; blank if Tmax record absent |
| `tmin_cell_lat`, `tmin_cell_lon` | nullable number | Original Tmin cell metadata; blank if Tmin record absent |
| `tmax`, `tmin` | nullable number | Original values; Celsius based on documented product provenance |
| `tmax_record_missing`, `tmin_record_missing` | boolean | Whether that source record was absent |
| `tmax_missing`, `tmin_missing` | boolean | Whether that temperature is blank |
| `temperature_pair_complete` | boolean | Both temperatures are present |

The CSV stores flags as `True` or `False` and leaves missing numeric values
blank. The JSON report records the in-memory types because the CSV does not
store them. This is how the table can be loaded in pandas while preserving
the exact binary floating-point values.

```python
import pandas as pd
daily = pd.read_csv("data/processed/daily_temperatures.csv", float_precision="round_trip")
daily["date"] = pd.to_datetime(daily["date"], format="%Y-%m-%d")
```

Coverage columns are `point_id`, `city`, `year`, `expected_days`, `observed_tmax`,
`observed_tmin`, `missing_tmax_records`, `missing_tmin_records`,
`missing_tmax_values`, `missing_tmin_values`, and `complete_pairs`. Counts are
integers. For partial-year custom date ranges, `expected_days` covers only the
configured dates.

## Real-data result (2026-10-31)

Our preparation run produced 140,256 city-day rows across 16 cities and 8,766
days, with 140,255 complete temperature pairs. Each raw file has 140,255 rows.
The checks found no unmatched source records, duplicate keys, city-coordinate
disagreements, cross-file grid disagreements or Tmin-above-Tmax observations.
The sole absent key is Guwahati, 2005-06-26, in both files. The complete output
retains that row with blank temperatures and cell metadata. Coverage has 384
city-year rows. The heat workflow also produced 5,856 threshold rows, 384 annual heat rows
and 16 period-comparison rows. All city-years pass coverage rules. Validation
passes with disclosed warnings for known source gaps, export date alignment,
the project-relative reference method and the documented station-network
change. Automated checks do not claim independent human sign-off.
