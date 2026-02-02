Not all components of EPOCH work as we would like: in many cases, they were designed for a specific brief and not updated, or became less valuable.

## MOP Load

The mop load acts to absorb any excess generation: where a timestep has a positive energy balance and is likely to export to the grid, the mop load will instead take as much of that energy as possible (up to a pre-set maximum).

This represents certain classes of flexible components or export limiters.

## EV Charging

EV chargers are stubbed out through most of the code: EPOCH takes in a number of small, fast, rapid and ultra chargers but always zeros out their load.
In theory, an EV charger would have a maximum power, a non-flexible minimum load and an amount of permitted flexibility.
They would then respond to the energy balance, claiming excess generation if available or throttling down to the minimum level if no excess energy is available within a timestep.

## Data Centres

The data centre components were designed for specific on-site containerised data centres with flexible loads and heat recovery.
They have a minimum load in kW, a maximum load in kW, and generate hot air to be used by the heating system.
The smarter data centre control modes and compute revenue were never completed.
