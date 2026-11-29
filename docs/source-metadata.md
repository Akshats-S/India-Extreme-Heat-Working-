# Source metadata and measurement limits

We checked the sources on 2026-10-31 and recorded the links and supporting
evidence in `config/source_metadata.json`. The preparation report includes a
fingerprint of that file.

## Verified product properties

IMD's [maximum-temperature product page](https://www.imdpune.gov.in/cmpg/Griddata/Max_1_Bin.html)
specifies Celsius, leap-year coverage and a 31-by-31 grid. Its coordinate axes
run from latitude 7.5 to 37.5 N and longitude 67.5 to 97.5 E in one-degree steps.
The supplied control-file example uses 99.9 as the undefined-value sentinel.

The [minimum-temperature product page](https://www.imdpune.gov.in/cmpg/Griddata/Min_1_Bin.html)
lists the same units and grid structure. It also notes that the network used
fewer stations (around 180) from 2008 onward. We noted this in the results because
the change may affect comparisons over time.

IMD's cited [product paper](https://www.imdpune.gov.in/cmpg/Griddata/Research%20paper.pdf)
describes interpolation from quality-controlled station observations to a
one-degree grid. The paper is by Srivastava, A. K., Rajeevan, M., and Kshirsagar, S. R.
(2009), Development of a high resolution daily gridded temperature data set
(1969-2005) for the Indian region, Atmospheric Science Letters,
[doi:10.1002/asl.232](https://doi.org/10.1002/asl.232).

The paper describes the original product. Coverage for later years comes from
the current product pages, and the paper does not independently validate every
later extension.

## Export interpretation and spatial checks

The CSV headers give no units and do not show whether the export changed the
numerical scale. We used the values as exported and treated them as Celsius
based on IMD's product documentation. That interpretation comes from the
documentation, without a value-by-value comparison against a separate download
of the binary archive.

We checked the exported `*_cell_lat` and `*_cell_lon` against IMD's documented
grid, allowing either node when two were equally close. For both Tmax and Tmin,
the coordinates matched the nearest nodes at all 16 city points. The export interface's implementation remains
undocumented. These interpolated estimates may miss local effects from the
coast, terrain or urban conditions. The check provides no evidence about
individual station readings or averages over city boundaries or one-degree
polygons.

## Dates and nighttime interpretation

The product pages and original paper identify daily maxima/minima, but do not
establish the exact clock-time window and date-label convention of these CSVs.
Station-forecast API observation times cannot establish the convention of a
different historical gridded product.

We kept the original dates and left Tmin on the date given in the file. We used
Tmax as a proxy for daytime temperature and Tmin as a proxy for nighttime
temperature. A compound flag means both thresholds were exceeded on the same
source date. The available documentation leaves it unclear whether those
daytime and nighttime periods were consecutive. The analysis leaves out
overnight duration and hourly heat exposure.

## Quality-control choices

We used a broad screening range of -90 to 60 degrees Celsius, inclusive, in
`config/preparation.json` to catch sentinel values and errors in units or parsing.
These project-specific limits are separate from IMD's official heatwave criteria.
A value can pass this check without being plausible for the location. The pipeline
reports out-of-range records as validation failures and keeps the raw values
intact.
The final check against the source documentation also rejects IMD's documented 99.9 sentinel,
even if a custom preparation configuration relaxes the broad upper bound.

The original inputs passed separate checks for finite values, unique keys,
full calendar coverage, nearest-grid agreement, grid agreement between files
and Tmin <= Tmax. We kept the original CSVs at their full numerical precision.
The data-sharing question for the project was resolved, and the replication
packages retain the IMD attribution and source links.
