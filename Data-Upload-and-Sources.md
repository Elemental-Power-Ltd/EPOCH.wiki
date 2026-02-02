# Data Upload

EPOCH takes in user data in user meter data, in the form of electricity and gas bills.

## Consumption Data Format
The data service will try its best to parse your provided meter data, including every format we have come across so far.
However, this process is relatively sensitive and can easily go wrong, so it's best to pre-process the data yourself.

The ideal format is a comma separated values (CSV) file, with the three columns `start_ts`, `end_ts` and `consumption_kwh`.
The `start_ts` and `end_ts` columns should be in an ISO-8601 format in UTC, with the `consumption_kwh` column being all the usage in times `start_ts <= time < end_ts`, such that the `end_ts` of one column is then the `start_ts` of the next column.

```
start_ts,end_ts,consumption_kwh
2024-07-01 00:00:00,2024-08-01 00:00:00,2412.3
2024-08-01 00:00:00,2024-09-01 00:00:00,2261.3
```

### No Gas Bills?

If you have an all-electric site that you want to analyse, or have oil bills instead, then you need to construct a synthetic gas bill to upload.
We use the "gas bills" (real or otherwise) to estimate heating and hot water loads.
To create a synthetic gas bill, perform regression of heating degree days against your electricity or oil usage to construct a heating load over time.
Add in any hot water loads that you know about in kWh, and then provide that in the three column format provided above.

## Third Party Data
EPOCH requires weather and solar yield data.
We have provided connections to VisualCrossing and Open-Meteo, but you have to ensure that you comply with their licence terms and get the appropriate API keys.
We also provide access to renewables.ninja, a project for which we are immensely grateful. 
You will also have to get your own (free) API key from their site.

Please respect these free sources of data; we have strived to enforce rate limits in the code but do not attempt to bypass them.
