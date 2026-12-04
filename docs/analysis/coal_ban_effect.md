# Coal ban effect – weather-normalised regression

Data exported: 2026-12-04T06:12:32+00:00. Heating-season days (Oct–Mar), city mean of stations with a complete day, HAC standard errors (7 lags).

| Pollutant | Specification | Days | Naive change | Weather-adjusted change | 95 % CI | p | R² |
|---|---|---:|---:|---:|---:|---:|---:|
| PM10 | no trend | 1977 | -37.5 % | **-37.8 %** | -41.6 … -33.8 % | 0.000 | 0.57 |
| PM10 | with trend | 1977 | -37.5 % | **-5.6 %** | -14.0 … +3.6 % | 0.227 | 0.62 |
| PM2.5 | no trend | 2129 | -40.6 % | **-41.2 %** | -45.1 … -37.0 % | 0.000 | 0.56 |
| PM2.5 | with trend | 2129 | -40.6 % | **+3.1 %** | -7.1 … +14.5 % | 0.564 | 0.62 |

How to read it:

* *Naive change* compares all heating-season days after 2019-09-01 with those before.
* *No trend*: relative difference after vs before the ban on days with the same weather, month and weekday.
* *With trend*: the step at the ban beyond a linear trend. A much smaller step than the no-trend effect means the improvement was gradual (stove replacement before the ban) rather than abrupt.
* This is an observational before/after design. Other changes in the same period (traffic, regional emissions, COVID-19 in 2020) are not separated. A control area without the ban (difference-in-differences) would strengthen the conclusion; see README.
