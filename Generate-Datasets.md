# Generate Datasets

The core simulation code can't run on coarse meter readings, and needs consistent high quality half hourly consumptions in kWh.
This requires an intermediate step between the upload of the raw meter data and the simulation, which we have termed *Generate Datasets*.
This process must be done once per site, and may take a minute or two depending on the complexity of the site.

## Extra Data to Provide
In the *Generate Datasets* workflow, you are prompted to provide some extra pieces of data.
These are all optional, and we provide sensible defaults if they are not available.

### Solar Locations
A solar location is a potential area on a site where solar panels can be installed, for example "South Facing Roof".
A site potentially has many solar locations, and we'll estimate the solar generation on each potential location.
A solar location has a tilt (representing the angle in degrees from being flat; a flat roof is at 0°, a wall is at 90° and a standard UK roof is at 35°), an azimuth (representing the angle in degrees from solar north; a south facing roof has an azimuth of 180°), a maximum power (representing the most peak power you could get if you filled that area with the best panels you could buy, measured in kWp), a human readable name (for example "South Facing Roof") and is either "Building Integrated" (roof mounted) or "Free" (freestanding, for example in a field).

We then get an hourly predicted solar generation on that solar location from the excellent renewables.ninja, assuming 15% losses in the system, crystalline silicon panels and no shading. 
This is linearly interpolated to give us half hourly AC generation.
 
### Baseline

The baseline represents the existing assets already at this site, which we will simulate as a point of comparison during the optimisation process.
For example, your site might have a 24 kWth gas boiler, a 23 kW grid import connection with 9 kW grid export, and a floor area of 90m^2.
Then, when we're calculating the cost and carbon savings of a potential new 6 kWth heat pump, we'll compare them to the baseline gas boiler.

### PHPP

PHPP is the Passive Haus Planning Package and we use it for assessing the heat loss of the site and building fabric.
If you are lucky enough to have one of these performed, we will parse the key tables and convert them into an internal format.
We will then use these in assessing the efficiency of insulation measures, and estimate their costs based on the affected areas.
If you do not have a PHPP, then we can't recommend insulation measures with EPOCH and they'll be skipped.
PHPP is documented at
https://passivehouse.com/04_phpp/04_phpp.htm
and there is an example document https://passiv.de/downloads/04_phpp_V9.6b_Passive_House_End_of_Terrace.pdf (link opens PDF)


# Resampling
The period that your meter data covers isn't always the period you want to simulate.
EPOCH will resample, synthesis and realign data to make sure that you can simulate any year you want regardless of the input data.

## Resampling Heat Loads
Heat loads are calculated by regressing the gas usage against a measure of the external weather, specifically the Building Adjusted Internal Temperature which we use to measure Heating Degree Days (B-HDD).
We will then calculate the heat load in your simulated year by re-using the modelled relationship between weather and heating to predict the new amount of heat required.

The Building Adjusted Heating Degree days are calculated with parameters for how much the sun, wind and humidity affect the temperature of your building.
These parameters are automatically calculated from a regression: we pick the best solar gain, wind loss and humidity discomfort parameters that mean the weather data aligns as well as possible with your heating data.

Domestic Hot Water loads are estimated from the intercept of the regression (they're the component of gas usage that doesn't change with the weather) and are redistributed randomly across each day using a Poisson distribution.
There is an excellent explainer of heating degree days at https://www.degreedays.net and the Building Adjusted Internal Temperature method is documented in a Nature Energy paper https://www.nature.com/articles/s41560-023-01341-5

This process assumes that your heating system is reasonably well controlled with either a central thermostat or TRVs (or ideally both).
If your system has poor controls, such as only a timer or weak temperature controls, then the regression process is likely to produce inaccurate numbers.

## Resampling Electrical Loads
You must provide a full year's worth of electricity consumption data for each site; this can be at monthly, daily or half hourly resolution. If you provide monthly or daily consumption values, then we use a combination of statistical methods to generate plausible half hourly synthetic data. Note that the data you provide does not have to match the period to be simulated. Where the simulated period lines up with any half hourly data you provide, we'll try to use as much of your data as possible. For example, if your data covers 2024-06-01 to 2025-06-01 and you want to simulate across 2025-01-01 to 2026-01-01, then we'll use the real data from 2025-01-01 to 2025-06-01 and generate synthetic data for the rest.

If you provide monthly data, these monthly totals are first distributed across the constituent days: we interpolate between each month's mean daily consumption to preserve longer-term trends and we account for public holidays and intraweek variation through simple reweighting of the resulting daily values.

Given daily electricity consumption values, our task is to generate synthetic half hourly time series with reasonable intraday profiles. We first classify each daily aggregate value as belonging to a day where the site is in active use (e.g. a normal working weekday), or an 'inactive' day (e.g. public holidays, weekends). For active days, a base load is assumed, equal to either the most recent or the next inactive day. This base load is subtracted from the daily aggregate for each active day, producing a baselined daily value. We then use the decoder component from a pre-trained LSTM-VAE to simulate an approximate half hourly intraday profile for each active day, conditioned on the baselined daily aggregate, and this simulated profile is added back to the assumed base load. For inactive days, the half hourly load is approximated as a constant by dividing the daily aggregate evenly across the 48 half-hour periods.

If you provide any half hourly electricity load data, we compare these data with the simulated approximate profiles to obtain residual half hourly time series of length 48 for each day. We then model these residual time series separately for active and inactive days. For each category, the trend is crudely estimated using the mean value at each half hour across all observed days and the remaining error series is modelled using an ARMA process. If you do not provide half hourly electricity load data, then pre-trained ARMA models and corresponding example trends are used instead.

Finally, we use the appropriate models to simulate trend-augmented error series to add to each simulated approximate intraday profile. The resulting values are clipped to ensure the synthetic loads stay within reasonable bounds, and the profiles are concatenated to obtain a full year's worth of half hourly electricity consumption data.

## Resampling Tariffs
If you simulate a previous year, we'll still use today's electrical tariffs as we feel they're a fairer representation of the likely costs and savings going foward.
For example, if you simulate 2022 you will get electrical costs in today's prices, rather than in 2022's prices.
We select a number of tariffs representing what was reasonably commercially available at the time of development: a fixed tariff, an Economy 7-like tariff with 7 cheap overnight hours, an Octopus Cosy-like tariff with cheap overnight and day periods and an expensive peak, and an Octopus Agile-like wholesale tariff.
We also offer a PPA modelling purchases directly from renewable generators where possible (or the grid as a fallback)

## Replacing Datasets

If you have half hourly data that you are confident in, you can replace a dataset in the Sites tab once the main bundle of datasets is generated.
To do this, first run a successful Generate All, then use the "Replace Dataset" button at the bottom of the Sites tab.
This will take in a CSV with a "start_ts", "end_ts" and data columns, which should have 17520 half hourly entries covering the same calendar year.
This will change the bundle, so might invalidate previous results generated with this bundle -- we'd recommend creating a fresh run of generate all before doing this process.
