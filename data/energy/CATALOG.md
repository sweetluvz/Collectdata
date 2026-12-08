# Data catalog: `energy`

Auto-generated after every collection run by `scripts/build_catalog.py`.

| Table | Files | Rows | Time column | From | To | Size |
|---|---:|---:|---|---|---|---:|
| `energy/aemo/price_demand` | 337 | 945,199 | `timestamp` | 1998-12-06T16:00Z | 2026-12-06T14:00Z | 29.8 MB |
| `energy/airquality/observed` | 53 | 1,524,504 | `time` | 2022-08-01T00:00Z | 2026-12-08T02:00Z | 23.9 MB |
| `energy/eia/fuel_prices` | 492 | 130,581 | `period` | 1986-01-02 | 2026-12-01 | 1007.2 KB |
| `energy/eia/fuel_type` | 102 | 73,923 | `period` | 2018-07-01T05:00Z | 2026-12-06T07:00Z | 47.0 MB |
| `energy/eia/interchange` | 138 | 100,225 | `period` | 2015-07-01T05:00Z | 2026-12-06T05:00Z | 60.4 MB |
| `energy/eia/region` | 138 | 100,252 | `period` | 2015-07-01T05:00Z | 2026-12-07T08:00Z | 59.3 MB |
| `energy/eia/retail_sales` | 309 | 114,948 | `period` | 2001-01 | 2026-09 | 1.8 MB |
| `energy/eia/subregion` | 96 | 69,513 | `period` | 2019-01-01T00:00Z | 2026-12-06T08:00Z | 12.2 MB |
| `energy/europe/power` | 144 | 2,185,593 | `timestamp` | 2015-01-01T00:00Z | 2026-12-07T06:45Z | 96.8 MB |
| `energy/europe/price` | 144 | 135,794 | `timestamp` | 2015-01-01T00:00Z | 2026-12-07T22:45Z | 4.5 MB |
| `energy/gb/carbon_intensity` | 112 | 161,775 | `timestamp` | 2017-09-11T23:00Z | 2026-12-07T23:30Z | 1.0 MB |
| `energy/gb/demand` | 131 | 187,811 | `timestamp` | 2016-02-29T23:30Z | 2026-12-07T07:30Z | 1.6 MB |
| `energy/gb/generation` | 133 | 191,571 | `timestamp` | 2015-12-31T23:30Z | 2026-12-07T07:30Z | 5.4 MB |
| `energy/nyiso/lbmp_da` | 324 | 236,112 | `timestamp` | 2000-01-01T05:00Z | 2026-12-08T04:00Z | 8.5 MB |
| `energy/nyiso/lbmp_rt` | 324 | 235,636 | `timestamp` | 2000-01-01T05:00Z | 2026-12-07T08:00Z | 8.7 MB |
| `energy/weather/era5` | 144 | 4,179,840 | `time` | 2015-01-01T00:00Z | 2026-12-02T23:00Z | 103.6 MB |
| `energy/weather/forecast` | 4 | 276,506 | `issued_at` | 2026-09-27T08:00Z | 2026-12-08T02:00Z | 27.0 MB |
| `energy/weather/observed` | 4 | 72,120 | `time` | 2026-09-24T00:00Z | 2026-12-08T02:00Z | 6.1 MB |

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
