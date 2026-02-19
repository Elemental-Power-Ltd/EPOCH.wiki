EPOCH can do multi-objective optimisation, finding the scenarios that lead to the best cost or carbon savings and the balance between them.

## Site Ranges

The key input to the optimiser is the "Site Range", which is the [range of potential assets](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/Site-Range-Parameters) you might want to consider and the sizes thereof.
For example, you might want to install solar panels but not know how much, so you'd select a site, add Solar Panels, and add a range between 1 and 100 kWp with a step size of 0.5 kWp (representing a single extra panel). EPOCH would then step over 1 kWp, 1.5 kWp, 2.0 kWp, ..., 99.5 kWp, 100 kWp to find the best size for you in terms of cost and carbon savings (for example, it might be 12 kWp on this aspect).

Where you have multiple ranges available, such as heat pumps between 1 kWth and 10 kWth and solar panels between 1 kWp and 10 kWp, EPOCH will look at all possible combinations to find a holistic view of what's best -- for example, it might find a 6 kWth heat pump and 9 kWp solar panels works best for your site if you want to save carbon.

## Objectives

All [metrics output by the simulator](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/EPOCH-Outputs) can be set as objectives for optimisation. 
A single or mulitple objectives can be selected. If a single objective is selected, at most one solution will be returned. If multiple objectives are selected, a list of Pareto optimal solutions will be returned.

It is recommended to select one financial objective (NPV balance, Operating Balance, ROI, etc...) and one carbon objective (Total Carbon Savings, Carbon Cost, etc...).

## Constraints

Upper and/or lower bounds can also be set on all [metrics output by the simulator](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/EPOCH-Outputs). These are treated as hard constraints. Solutions exceeding constraints are deemed infeasible and won't be considered if feasible solutions are found. When comparing two infeasible solutions, the least infeasible solution is favoured.

Currently, the GUI only supports upper bounds on CAPEX at a site and portfolio level.
However, a set of [default constraints](https://github.com/Elemental-Power-Ltd/EPOCH/blob/abcf2ee43096d48bc596b8f30277641eab74e192/optimisation_service/app/internal/constraints.py#L206) are applied to all tasks received by the optimisation service. These are limits on the following shortfalls to ensure that all solutions respect the sites' energy demands:

- total_electrical_shortfall : Limited to 1 kWh
- total_ch_shortfall : Limited to 1% of the year's central heating load
- total_dhw_shortfall : Limited to 1% of the year's domestic hot water load
- total_heat_shortfall : Limited to 1% of the year's central heating load + domestic hot water load
- peak_hload_shortfall : Enforces the peak hload defined by the site PHPP

## Algorithms

There are 4 algorithms to chose from to tackle the optimisation.

For all single objective optimisation problems it is recommended to use NSGA-II.

For multi-objective optimisation problems without a portfolio CAPEX constraint, it is recommended to use:
* NSGA-II or Separated NSGA-II x NSGA-II if there are fewer than 10 sites
* Separated NSGA-II if there are more than 10 sites

For multi-objective optimisation problems with a portfolio CAPEX constraint, it is recommended to use:  
* NSGA-II if there are fewer than 10 sites
* Bayesian if there are more than 10 sites

### NSGA-II

A simple implementation of NSGA-II. Can optimise a single site or a portfolios of sites.

### Separated NSGA-II

Only applicable to portfolio problems.
Re-implements the above NSGA-II algorithm to optimise each site in the portfolio individually and then recombines the site solutions into portfolio solutions. Portfolio level constraints are only applied as a filter when recombining the solutions, hence, this method does not work well with portfolio level constraints.

### Separated NSGA-II x NSGA-II

Chains the Separated NSGA-II and NSGA-II algorithms in sequence. The Separated NSGA-II solutions are used to initialise the NSGA-II population. This can help will 

### Bayesian

Only applicable to portfolio problems with a portfolio level CAPEX upper bound.

Portfolios are separated into multiple sub-portfolios, and the Bayesian optimiser's task is to optimise the distribution of CAPEX across these sub-portfolios. Hence, at each generation, the Bayesian optimiser proposes candidate CAPEX allocations. Each sub-portfolio is then optimised with the NSGA-II algorithm, and solutions are recombined together to generate portfolio solutions.
