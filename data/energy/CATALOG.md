# Data catalog: `energy`

Auto-generated after every collection run by `scripts/build_catalog.py`.

| Table | Files | Rows | Time column | From | To | Size |
|---|---:|---:|---|---|---|---:|
| `energy/aemo/price_demand` | 336 | 943,471 | `timestamp` | 1998-12-06T16:00Z | 2026-11-30T14:00Z | 29.7 MB |
| `energy/airquality/observed` | 53 | 1,518,744 | `time` | 2022-08-01T00:00Z | 2026-12-02T02:00Z | 23.6 MB |
| `energy/eia/fuel_prices` | 491 | 130,532 | `period` | 1986-01-02 | 2026-11-24 | 1001.4 KB |
| `energy/eia/fuel_type` | 102 | 73,803 | `period` | 2018-07-01T05:00Z | 2026-12-01T07:00Z | 46.6 MB |
| `energy/eia/interchange` | 137 | 100,084 | `period` | 2015-07-01T05:00Z | 2026-11-30T08:00Z | 60.2 MB |
| `energy/eia/region` | 138 | 100,126 | `period` | 2015-07-01T05:00Z | 2026-12-02T02:00Z | 59.1 MB |
| `energy/eia/retail_sales` | 309 | 114,948 | `period` | 2001-01 | 2026-09 | 1.8 MB |
| `energy/eia/subregion` | 96 | 69,393 | `period` | 2019-01-01T00:00Z | 2026-12-01T08:00Z | 12.1 MB |
| `energy/europe/power` | 144 | 2,181,848 | `timestamp` | 2015-01-01T00:00Z | 2026-12-02T01:00Z | 96.3 MB |
| `energy/europe/price` | 144 | 135,314 | `timestamp` | 2015-01-01T00:00Z | 2026-12-02T22:45Z | 4.4 MB |
| `energy/gb/carbon_intensity` | 112 | 161,487 | `timestamp` | 2017-09-11T23:00Z | 2026-12-01T23:30Z | 1018.4 KB |
| `energy/gb/demand` | 131 | 187,512 | `timestamp` | 2016-02-29T23:30Z | 2026-12-01T02:00Z | 1.6 MB |
| `energy/gb/generation` | 133 | 191,272 | `timestamp` | 2015-12-31T23:30Z | 2026-12-01T02:00Z | 5.3 MB |
| `energy/nyiso/lbmp_da` | 324 | 235,968 | `timestamp` | 2000-01-01T05:00Z | 2026-12-02T04:00Z | 8.5 MB |
| `energy/nyiso/lbmp_rt` | 324 | 235,486 | `timestamp` | 2000-01-01T05:00Z | 2026-12-01T02:00Z | 8.7 MB |
| `energy/weather/era5` | 143 | 4,173,360 | `time` | 2015-01-01T00:00Z | 2026-11-26T23:00Z | 103.0 MB |
| `energy/weather/forecast` | 4 | 263,506 | `issued_at` | 2026-09-27T08:00Z | 2026-12-02T02:00Z | 25.6 MB |
| `energy/weather/observed` | 4 | 66,360 | `time` | 2026-09-24T00:00Z | 2026-12-02T02:00Z | 5.5 MB |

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
