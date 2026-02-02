## All
| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Age | Years | How old this component is, in years, used for NPV calculations. | The age of the component, or leave at 0 if it's going to be installed new. * |
| Lifetime | Years | How long you expect this component to live for, used in NPV calculations | We've put reasonable defaults per-asset in so you can ignore this unless NPV is important to you. * |
| Incumbent | Boolean | Whether this asset already exists -- if yes, we won't cost it! Make sure this is False before you scan over a component otherwise upgrades will be free | True if the component already exists and won't change, False otherwise. |
| COMPONENT_IS_MANDATORY | Boolean | Whether we must include this component in the search space -- if no, we'll consider scenarios without this component. | True if you definitely want this, False otherwise. |

\* _Be careful not to change the age or lifetime of any incumbent components within the Site Range without also changing the baseline. For these components, you should change the baseline and let the gui propagate the values through into the SiteRange._

## Grid
| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Grid Import | kW | The maximum amount of instantaneous power that can be drawn through the grid connection before the DNO cutout fuse melts | Modern domestic properties have a 23 kW connection; larger sites may have 100 kW|
| Grid Export | kW | The maximum amount of instantaneous power that can be exported through the grid connection, often limited by a G98 or G99 agreement. | Domestic properties tend to be allowed 3.68 kW grid export without special permission, or roughly 10 kW with a G99. If unsure, set to the same as the grid import. |
| Import Headroom | % | Fraction of the grid import that we should leave free in the modelling, just in case!|  25% is reasonable.  |
| Tariff Index | Integer | The zero-indexed reference to the tariff you want to use; insert many of these in different boxes to scan over a range of tariffs and find what's best. | Generally, 0 = Fixed, 1 = Agile, 2 = Peak, 3 = Overnight, 4 = PPA but check the Sites tab to make sure. |
| Export Tariff | £ / kWh | Fixed amount that you are paid per exported kWh of electricity. | A reasonable SEG rate is £0.03 / kWh, but a good domestic rate might be £0.15 / kWh |

## Building

| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Scalar Heat Load | Scaler | How much to multiplicatively increase or decrease the heat load by to represent insulation crudely | Leave at 1.0 | 
| Scalar Electrical Load | Scaler | How much to multiplicatively increase or decrease the electrical load by | Leave at 1.0 | 
| Fabric Intervention Index | Integer | Zero-indexed reference to a set of insulation measures; check the sites tab for the options. Generally 0 means no insulation and higher indices mean more insulation. | Leave at 0 if you don't have a PHPP |
| Floor area | m^2 | Internal heated accessible floor area in m^2, used for energy efficiency calculations. | Ignore if you don't know it. |

## Data Centre
Data Centres aren't used much in the simulation, but can be treated as a source of revenue and hot air for an air to water heat pump.

 | Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Maximum Load | kW | How much power the data centre can draw working at full capacity. | One GPU is roughly 1 kW |
| Hotroom Temp | Celsius | The temperature of the hot air being exhausted from the data centre | 60C is reasonable, but depends on the specifications of your data centre cooling system |

## Domestic Hot Water
Hot water tanks are fed by heat pumps, gas boilers, an electric immersion heater and a solar diverter depending on the site setup and energy flows.

| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Cylinder Volume | Litres | How much hot water is stored in the cylinder at once | Domestic cylinders are roughly 150L | 

## Electric Vehicles

Vestigial -- no longer works in the simulation.

## Energy Storage System

| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Capacity | kWh | How much energy is accessibly stored in the battery when fully charged. | Enough to cover 3 hours of evening peak; domestic systems tend to be 10 kWh |
| Charge Power | kW | Maximum charge rate of this battery | Often enough to charge the battery in 3 hours |
| Discharge Power | kW | Maximum discharge rate of this battery | Often enough to discharge the battery in 3 hours |
| Battery Mode | Enum | Configuration for the battery representing commonly available modes. | CONSUME is often an "eco" mode, storing excess solar and discharging, and CONSUME_PLUS is a tariff-aware mode. |
| Initial Charge | kWh | Initial state of charge | Leave at 0 otherwise you'll get false free energy. |

## Gas Heater

| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Maximum Output | kW thermal | Maximum hot water + heating power that this boiler can deliver in kW; make sure this is enough to meet your heat load in the baseline scenario! | A standard combi boiler is 24 kWth |
| Gas Type | Enumeration | Type of gas this boiler burns, either mains or LPG | Prefer Mains |
| Boiler Efficiency | % | Amount of burned gas that turns into useful heat | 85% is reasonable for a modern system but may be higher for a recent well maintained combi. |
| Fixed Gas Price | £ / kWh | Price of the burned mains gas | Set at a default if £0.068 / kWh at the peak of the energy price crisis. |

## Heat Pump
Represents an air-to-water (ASHP) heat pump which can draw heat either from ambient air or a hot room. 
Provides both heating and DHW.

| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Heat Power | kW thermal | Maximum thermal output from this heat pump. | For a domestic property, this tends to be 6 kWth. Make sure this will meet your heat load! |
| Heat Source | Enumeration | Where the heat comes from | Prefer AMBIENT unless you have a data centre and know what you're doing. |
| Send Temp | Celsius or Integer | Flow temperature sent from the ASHP; this affects COP but isn't suitable to assess a maximum flow temperature for commissioning as we don't take radiators into account. Small integers represent weather compensation profiles. | Hard coded to Weather Compensation Mode 2, sorry!|

## MOP
A MOP load will "mop up" any available electricity to avoid export. You probably don't need this. The mop component does not contribute value towards any of the financial metrics.

| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Maximum Load | kW | How much excess electricity can this load soak up? | Whatever your excess load is. |

## Solar Panel

| Parameter | Units | Meaning | Reasonable Values |
|-----------|-------|---------|------------|
| Yield Scalar | kWp | How large a solar array to place at this location, measured in terms of its peak generation | Panels are roughly 0.5 kWp each; a domestic roof can support about 5 kWp |
| Yield Index | Integer | Where to place the solar panels? If you have set multiple solar locations, select which ones where. | 0 to use the default, 1-N if you have added extra solar locations. |

