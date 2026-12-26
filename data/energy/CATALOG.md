# Data catalog: `energy`

Auto-generated after every collection run by `scripts/build_catalog.py`.

| Table | Files | Rows | Time column | From | To | Size |
|---|---:|---:|---|---|---|---:|
| `energy/aemo/price_demand` | 337 | 950,671 | `timestamp` | 1998-12-06T16:00Z | 2026-12-25T14:00Z | 30.3 MB |
| `energy/airquality/observed` | 53 | 1,541,944 | `time` | 2022-08-01T00:00Z | 2026-12-26T06:00Z | 25.0 MB |
| `energy/eia/fuel_prices` | 492 | 130,701 | `period` | 1986-01-02 | 2026-12-15 | 1021.3 KB |
| `energy/eia/fuel_type` | 102 | 74,211 | `period` | 2018-07-01T05:00Z | 2026-12-18T07:00Z | 47.7 MB |
| `energy/eia/interchange` | 138 | 100,492 | `period` | 2015-07-01T05:00Z | 2026-12-17T08:00Z | 61.0 MB |
| `energy/eia/region` | 138 | 100,520 | `period` | 2015-07-01T05:00Z | 2026-12-18T12:00Z | 59.9 MB |
| `energy/eia/retail_sales` | 309 | 114,948 | `period` | 2001-01 | 2026-09 | 1.8 MB |
| `energy/eia/subregion` | 96 | 69,801 | `period` | 2019-01-01T00:00Z | 2026-12-18T08:00Z | 12.3 MB |
| `energy/europe/power` | 144 | 2,197,288 | `timestamp` | 2015-01-01T00:00Z | 2026-12-23T12:00Z | 98.4 MB |
| `energy/europe/price` | 144 | 137,426 | `timestamp` | 2015-01-01T00:00Z | 2026-12-24T22:45Z | 4.6 MB |
| `energy/gb/carbon_intensity` | 112 | 162,569 | `timestamp` | 2017-09-11T23:00Z | 2026-12-26T23:30Z | 1.0 MB |
| `energy/gb/demand` | 131 | 188,719 | `timestamp` | 2016-02-29T23:30Z | 2026-12-26T05:30Z | 1.6 MB |
| `energy/gb/generation` | 133 | 192,479 | `timestamp` | 2015-12-31T23:30Z | 2026-12-26T05:30Z | 5.5 MB |
| `energy/nyiso/lbmp_da` | 324 | 236,568 | `timestamp` | 2000-01-01T05:00Z | 2026-12-27T04:00Z | 8.5 MB |
| `energy/nyiso/lbmp_rt` | 324 | 236,090 | `timestamp` | 2000-01-01T05:00Z | 2026-12-26T06:00Z | 8.8 MB |
| `energy/weather/era5` | 144 | 4,197,120 | `time` | 2015-01-01T00:00Z | 2026-12-20T23:00Z | 105.1 MB |
| `energy/weather/forecast` | 4 | 330,786 | `issued_at` | 2026-09-27T08:00Z | 2026-12-26T06:00Z | 32.8 MB |
| `energy/weather/observed` | 4 | 89,560 | `time` | 2026-09-24T00:00Z | 2026-12-26T06:00Z | 7.6 MB |

## Backfill progress

| Source | Range | Chunks done | Skipped (no data) | Remaining |
|---|---|---:|---:|---:|
| `aemo` | 1998-12-01 .. 2026-09-27 | 334 / 334 | 0 | complete |
| `airquality` | 2022-08-01 .. 2026-09-27 | 200 / 200 | 0 | complete |
| `eia` | 2015-07-01 .. 2026-09-27 | 93 / 135 | 42 | complete |
| `eia_bulk` | 2015-07-01 .. 2026-09-27 | 7 / 7 | 0 | complete |
| `eia_market` | 1986-01-01 .. 2026-09-27 | 41 / 41 | 0 | complete |
| `era5` | 2015-01-01 .. 2026-09-27 | 480 / 480 | 0 | complete |
| `europe_power` | 2015-01-01 .. 2026-09-27 | 1410 / 1410 | 0 | complete |
| `europe_price` | 2015-01-01 .. 2026-09-27 | 141 / 141 | 0 | complete |
| `gb` | 2016-01-01 .. 2026-09-27 | 129 / 129 | 0 | complete |
| `nyiso_da` | 2000-01-01 .. 2026-09-27 | 321 / 321 | 0 | complete |
| `nyiso_rt` | 2000-01-01 .. 2026-09-27 | 321 / 321 | 0 | complete |
