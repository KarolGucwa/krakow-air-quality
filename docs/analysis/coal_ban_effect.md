# Coal ban effect – weather-normalised regression

Data exported: 2026-12-23T12:24:02+00:00. Heating-season days (Oct–Mar), city mean of stations with a complete day, HAC standard errors (7 lags).

| Pollutant | Specification | Days | Naive change | Weather-adjusted change | 95 % CI | p | R² |
|---|---|---:|---:|---:|---:|---:|---:|
| PM10 | no trend | 1996 | -37.8 % | **-38.1 %** | -41.8 … -34.1 % | 0.000 | 0.57 |
| PM10 | with trend | 1996 | -37.8 % | **-5.2 %** | -13.7 … +4.0 % | 0.259 | 0.62 |
| PM2.5 | no trend | 2148 | -40.8 % | **-41.6 %** | -45.4 … -37.4 % | 0.000 | 0.56 |
| PM2.5 | with trend | 2148 | -40.8 % | **+3.8 %** | -6.5 … +15.2 % | 0.485 | 0.62 |

How to read it:

* *Naive change* compares all heating-season days after 2019-09-01 with those before.
* *No trend*: relative difference after vs before the ban on days with the same weather, month and weekday.
* *With trend*: the step at the ban beyond a linear trend. A much smaller step than the no-trend effect means the improvement was gradual (stove replacement before the ban) rather than abrupt.
* This is an observational before/after design. Other changes in the same period (traffic, regional emissions, COVID-19 in 2020) are not separated. A control area without the ban (difference-in-differences) would strengthen the conclusion; see README.
