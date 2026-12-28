# Coal ban effect – weather-normalised regression

Data exported: 2026-12-28T14:26:26+00:00. Heating-season days (Oct–Mar), city mean of stations with a complete day, HAC standard errors (7 lags).

| Pollutant | Specification | Days | Naive change | Weather-adjusted change | 95 % CI | p | R² |
|---|---|---:|---:|---:|---:|---:|---:|
| PM10 | no trend | 2001 | -37.9 % | **-38.2 %** | -42.0 … -34.3 % | 0.000 | 0.57 |
| PM10 | with trend | 2001 | -37.9 % | **-4.9 %** | -13.4 … +4.5 % | 0.298 | 0.62 |
| PM2.5 | no trend | 2153 | -41.0 % | **-41.7 %** | -45.5 … -37.6 % | 0.000 | 0.56 |
| PM2.5 | with trend | 2153 | -41.0 % | **+4.1 %** | -6.3 … +15.6 % | 0.454 | 0.62 |

How to read it:

* *Naive change* compares all heating-season days after 2019-09-01 with those before.
* *No trend*: relative difference after vs before the ban on days with the same weather, month and weekday.
* *With trend*: the step at the ban beyond a linear trend. A much smaller step than the no-trend effect means the improvement was gradual (stove replacement before the ban) rather than abrupt.
* This is an observational before/after design. Other changes in the same period (traffic, regional emissions, COVID-19 in 2020) are not separated. A control area without the ban (difference-in-differences) would strengthen the conclusion; see README.
