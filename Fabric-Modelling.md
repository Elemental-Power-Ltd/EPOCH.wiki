# Fabric Modelling

## Background

EPOCH can assess the impact of fabric improvements to a given building by modifying the "heat load" that building requires.
The heat load is a half hourly time series of how much thermal energy the building needs to remain at its preferred temperatures, and we calculate this from regression analysis of the existing heating system.
A detailed view of the regression analysis can be found in the [Generate Datasets](https://github.com/Elemental-Power-Ltd/inti/wiki/Generate-Datasets#resampling-heat-loads) article.

The costs and efficacy of insulation & fabric improvements are difficult to analyse and model without a full structure of the building.
During the AlchemAI project, we used third party fabric surveys of buildings using the Passivhaus Planning Package (PHPP); this methodology is proprietary and we can't include complete PHPP surveys in our open source release.

## PHPP

The structural survey performed as part of a PHPP estimates the area and U-value of all materials in a building.
We calculate a "peak heat loss" $ \Theta $ using these areas $ i $ and U-values: we take a temperature difference value $ \Delta T $ for a cold day, generally -2 celsius, and calculate\
$$ 
\Theta = \sum_{i \in \text{elements}  A_{i} \times U_{i} \times \Delta T 
$$

We also add in ventilation heat loss with an estimated number of air changes per hour based on the calculated internal air volume of the building.

Fabric improvements are then applied by looking up a new U-value in a pre-provided table, and checking which relevant elements would need replacing (for example, if we asked for double glazing and a site had Window A single glazed and Window B triple glazed, we'd overwrite only the U-value for window A).
We then re-calculate the peak heat loss and see what fraction of the energy is saved. 
This fraction is then applied to the total heat loss time series: if re-insulating the ceiling void drops the peak heat loss from 20 kWth to 18 kWth, then there is a corresponding drop of 10% to all entries in the heat loss time series.

The peak heat loss may be larger or smaller than the largest in-use heat loss; this may be the case if the PHPP is inaccurate or if the building has different temperature settings to our assumptions. 

We calculate the costs of the interventions by looking at a fixed table of prices per m^2; these were correct from our industry sources as of March 2024 but may be out of date or regionally different for your site.
Only the interventions we actually apply are costed (for example, we'd only cost for replacing window A in the previous example).

## Feasible Interventions
Not all fabric interventions are feasible for a given site.
In the dataset generation process, you're prompted with a list of all the interventions we can model.

## Limitations and Future Work
