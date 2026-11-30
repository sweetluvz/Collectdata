# Data catalog: `energy`

Auto-generated after every collection run by `scripts/build_catalog.py`.

| Table | Files | Rows | Time column | From | To | Size |
|---|---:|---:|---|---|---|---:|
| `energy/aemo/price_demand` | 336 | 943,183 | `timestamp` | 1998-12-06T16:00Z | 2026-11-29T14:00Z | 30.1 MB |
| `energy/airquality/observed` | 52 | 1,517,064 | `time` | 2022-08-01T00:00Z | 2026-11-30T08:00Z | 24.9 MB |
| `energy/eia/fuel_prices` | 491 | 130,532 | `period` | 1986-01-02 | 2026-11-24 | 1.0 MB |
| `energy/eia/fuel_type` | 101 | 73,755 | `period` | 2018-07-01T05:00Z | 2026-11-29T07:00Z | 47.9 MB |
| `energy/eia/interchange` | 137 | 100,057 | `period` | 2015-07-01T05:00Z | 2026-11-29T05:00Z | 61.1 MB |
| `energy/eia/region` | 137 | 100,084 | `period` | 2015-07-01T05:00Z | 2026-11-30T08:00Z | 60.0 MB |
| `energy/eia/retail_sales` | 309 | 114,948 | `period` | 2001-01 | 2026-09 | 1.8 MB |
| `energy/eia/subregion` | 95 | 69,345 | `period` | 2019-01-01T00:00Z | 2026-11-29T08:00Z | 12.4 MB |
| `energy/europe/power` | 143 | 2,180,565 | `timestamp` | 2015-01-01T00:00Z | 2026-11-30T06:45Z | 98.3 MB |
| `energy/europe/price` | 143 | 135,122 | `timestamp` | 2015-01-01T00:00Z | 2026-11-30T22:45Z | 4.6 MB |
| `energy/gb/carbon_intensity` | 111 | 161,439 | `timestamp` | 2017-09-11T23:00Z | 2026-11-30T23:30Z | 1.0 MB |
| `energy/gb/demand` | 130 | 187,476 | `timestamp` | 2016-02-29T23:30Z | 2026-11-30T08:00Z | 1.6 MB |
| `energy/gb/generation` | 132 | 191,236 | `timestamp` | 2015-12-31T23:30Z | 2026-11-30T08:00Z | 5.4 MB |
| `energy/nyiso/lbmp_da` | 324 | 235,944 | `timestamp` | 2000-01-01T05:00Z | 2026-12-01T04:00Z | 8.5 MB |
| `energy/nyiso/lbmp_rt` | 323 | 235,456 | `timestamp` | 2000-01-01T05:00Z | 2026-11-29T20:00Z | 8.8 MB |
| `energy/weather/era5` | 143 | 4,172,160 | `time` | 2015-01-01T00:00Z | 2026-11-24T23:00Z | 104.8 MB |
| `energy/weather/forecast` | 3 | 259,906 | `issued_at` | 2026-09-27T08:00Z | 2026-11-30T08:00Z | 28.0 MB |
| `energy/weather/observed` | 3 | 64,680 | `time` | 2026-09-24T00:00Z | 2026-11-30T08:00Z | 5.8 MB |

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
