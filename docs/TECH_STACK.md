# Technology Investigation

## Status

The stack is a proposal from the project overview, not a decision. Developer is solo, has basic frontend/backend/database knowledge, is new to geospatial data, and has no current hosting/data budget.

| Area | Proposal | Alternatives to compare | Evidence needed |
|---|---|---|---|
| Frontend | Next.js/React | React with Vite | Map/date/result prototype, routing and deploy complexity |
| API | Python/FastAPI | Django or another small Python API | Validate requests and analysis flow; compare maintenance |
| Database | PostgreSQL/PostGIS | PostgreSQL without spatial extension; managed spatial DB | Confirm spatial query needs and current cost/limits |
| Raster | Rasterio, NumPy, GeoPandas | xarray/rioxarray or hosted processing | Retrieve two observations and calculate documented water metric |
| Visualization | NASA GIBS | Other tiles/static imagery | Verify dates, layer, projection, geographic coverage |
| Scientific data | Sentinel-2; maybe Landsat | Other open products | Verify bands, revisit dates, cloud mask, resolution, license, access |
| AI | LLM grounded in structured results | Templates or defer AI | Grounding, uncertainty, privacy, failure behavior, cost |
| Report/hosting | Undecided | Browser export/HTML; low-cost hosts | Sample report and current deployment limits |

Compare official documentation for current compatibility and pricing. Record requirement, alternatives, test, drawbacks, and what evidence would change each choice. Do not install packages until the setup plan is reviewed.

## First experiment

Select a Bengaluru lake; retrieve two suitable spectral observations; verify bands and masking; calculate water area and valid-pixel percentage; record source, dates, resolution, clouds, missing data, and limitations. GIBS tiles are for visualization unless verified otherwise.
