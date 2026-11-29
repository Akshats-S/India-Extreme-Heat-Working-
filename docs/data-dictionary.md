# Data dictionary (raw IMDWeb files)

We used `src/audit_raw_data.py` to check the structure of the two raw CSVs. The
files are in `data/raw/` (see `data/README.md`).

## Which file is which

We identified the temperature in each file from its column header.

| Local file name (as downloaded) | Value column | Variable |
|---|---|---|
| `imdweb_B3KKauQB.csv` | `tmax` | Daily maximum temperature |
| `imdweb_5PfvCU0D.csv` | `tmin` | Daily minimum temperature |

IMDWeb assigns a new random name each time a file is downloaded, so the column
header is the reliable way to tell the two files apart.

## Columns

| Column | In file | Description |
|---|---|---|
| `time` | both | Date, `YYYY-MM-DD` |
| `point_id` | both | Integer 0-15 identifying one of the 16 study points |
| `lat`, `lon` | both | Coordinates of the point (city location) |
| `tmax_cell_lat`, `tmax_cell_lon` | tmax file | Coordinates of the 1-degree grid cell the value comes from |
| `tmin_cell_lat`, `tmin_cell_lon` | tmin file | Same, for the tmin file |
| `tmax` | tmax file | Daily maximum temperature value |
| `tmin` | tmin file | Daily minimum temperature value |

The units were missing from both CSVs. We treated the temperatures as Celsius
based on the IMD product documentation and kept the exported values without
conversion. The export format accounts for values such as `22.329999923706055`,
which show float32-style precision. The source evidence and the limits on how
we interpreted the export dates are recorded in [source-metadata.md](source-metadata.md).

## Observed structure

| Check | Result |
|---|---|
| Rows per file | 140,255 |
| Date range | 2001-01-01 to 2024-12-31 (8,766 calendar days) |
| Points | 16 (`point_id` 0-15) |
| Expected rows (16 x 8,766) | 140,256 |
| Empty cells | none in any column |
| Duplicate (time, point_id) rows | none |
| Missing location-date | `point_id` 14, 2005-06-26 (absent from both files) |
| Match between files on (time, point_id) | exact (140,255 of 140,255) |
| Rows where tmin > tmax | 0 |

We kept the row for the missing date in the full calendar. Both temperatures
are blank, and the missing record and value flags are set. That is the only
missing key allowed by `config/preparation.json`. Any other gap fails
validation. The default run includes the seasonal heat indicators, and
`--skip-heat` stops after preliminary preparation. The two workflows are
described in [preparation.md](preparation.md) and [heat-output-schema.md](heat-output-schema.md).

## Study points

We recorded the coordinates and grid cells as they appear in the files. The
city names came from `config/cities.geojson`. We checked in code that its 16
point coordinates match the CSV coordinates exactly in `point_id` order.

| point_id | lat | lon | grid cell lat, lon (tmax file) | City (from cities.geojson) |
|---|---|---|---|---|
| 0 | 28.6139 | 77.2090 | 28.5, 77.5 | Delhi |
| 1 | 26.9124 | 75.7873 | 26.5, 75.5 | Jaipur |
| 2 | 23.0225 | 72.5714 | 23.5, 72.5 | Ahmedabad |
| 3 | 19.0760 | 72.8777 | 19.5, 72.5 | Mumbai |
| 4 | 18.5204 | 73.8567 | 18.5, 73.5 | Pune |
| 5 | 26.8467 | 80.9462 | 26.5, 80.5 | Lucknow |
| 6 | 25.5941 | 85.1376 | 25.5, 85.5 | Patna |
| 7 | 22.5726 | 88.3639 | 22.5, 88.5 | Kolkata |
| 8 | 23.2599 | 77.4126 | 23.5, 77.5 | Bhopal |
| 9 | 21.1458 | 79.0882 | 21.5, 79.5 | Nagpur |
| 10 | 17.3850 | 78.4867 | 17.5, 78.5 | Hyderabad |
| 11 | 12.9716 | 77.5946 | 12.5, 77.5 | Bengaluru |
| 12 | 13.0827 | 80.2707 | 13.5, 80.5 | Chennai |
| 13 | 20.2961 | 85.8245 | 20.5, 85.5 | Bhubaneswar |
| 14 | 26.1445 | 91.7362 | 26.5, 91.5 | Guwahati |
| 15 | 9.9312 | 76.2673 | 9.5, 76.5 | Kochi |

The heat workflow checked the exported grid coordinates for both variables.
All 16 assignments matched the nearest nodes of IMD's documented grid. The
export interface's extraction code is undocumented, and there is still some
uncertainty about how well one grid value represents conditions across a city.
