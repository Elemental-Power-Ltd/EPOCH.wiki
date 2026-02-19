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

For multi-objective optimisation problems, the size of the Pareto-font can exceed the limits of each of the algorithms.  
Since, the size of the Pareto-front is related to the choice and number of objectives, constraints and asset ranges, it is difficult to make definite recommendations, however, we broadly recommend the following:

For bi-objective optimisation problems without a portfolio CAPEX constraint, it is recommended to use:
* NSGA-II if there are 10 or fewer sites
* Separated NSGA-II x NSGA-II if there are 6 to 10 sites
* Separated NSGA-II if there are more than 10 sites

For bi-objective optimisation problems with a portfolio CAPEX constraint, it is recommended to use:  
* NSGA-II if there are 5 or fewer sites
* Separated NSGA-II x NSGA-II if there are 6 to 10 sites
* Pseudo-Bayesian if there are more than 10 sites

For many-objective optimisation problems, try using NSGA-II or Sudo-Bayesian.

If you have a very large portfolio (greater than 20 sites), start with coarse site ranges and use the results to identify promising regions. Once you have a rough idea of good solutions, refine the search space and run a more granular optimisation to improve solution quality.

### NSGA-II

#### Description

A simple implementation of NSGA-II, a population based genetic algorithm.  
It uses mutations and mating to evolve a diverse population of solutions toward the Pareto-optimal front.  

#### Limitations

NSGA-II has inherent computational and memory limitations that become pronounced for large populations and high-dimensional objective spaces.  
In particular, the non-dominated sorting and selection step compares dominance relations across all solutions (population & offpsring). The memory footprint of this step grows rapidly with population size, number of offspring, number of objectives and non-dominated solutions (Pareto optimal).  
This growth can lead to out-of-memory errors. To ensure stable execution, we cap the combined population size (pop_size + n_offsprings) at 10,000.  
While this safeguard prevents excessive memory usage, it also introduces a limitation for problems with very large Pareto fronts. When the true Pareto front contains more than approximately 5,000 solutions, NSGA-II may begin to underperform, as the algorithm lacks sufficient population capacity to preserve diversity. Since diversity maintenance is critical for forward exploration in multi-objective optimization, this constraint can reduce solution quality in such large-front scenarios. Hence, why we recommend only using the NSGA-II algorithm for bi-objective problems with fewer than 10 sites.

#### Hyperparameters

| Name | Description | Default |
|------|-------------|---------|
| `pop_size` | Size of the population maintained at each generation. Larger populations improve diversity and Pareto front coverage but increase computational cost; smaller populations run faster but may converge prematurely. | `256` |
| `n_offsprings` | Number of offspring generated through crossover at each generation. Higher values improve exploration and convergence speed, while lower values reduce computational requirments. | `128` |
| `prob_crossover` | Probability of applying crossover between two parents. Higher values encourage exploration, while lower values emphasize exploitation. | `0.2` |
| `n_crossover` | Number of crossover points used during recombination. Higher values encourage exploration, while lower values emphasize exploitation. | `2` |
| `prob_mutation` | Probability of applying mutation to each offspring. Higher values encourage exploration, while lower values emphasize exploitation. | `0.8` |
| `std_scaler` | Scales the standard deviation of the mutation’s normal distribution. Larger values lead to more aggressive mutations, useful early in optimization; smaller values support fine local search later on. | `1.0` |
| `tol` | Minimum required improvement in the population’s best fitness over a given period for the algorithm to continue. Increasing this leads to earlier termination; decreasing it allows longer refinement. | `0.1` |
| `period` | Number of generations considered when checking fitness improvement for termination. Reducing this leads to earlier termination; Increasing it allows longer refinement. | `50` |
| `cv_tol` | Minimum required improvement in the best constraint violation over a given period. Lower values enforce stricter convergence on feasibility; higher values allow earlier termination when constraints change slowly. | `0.001` |
| `cv_period` | Number of generations considered when checking constraint violation improvement. Increasing this smooths noisy constraint behavior but delays termination decisions. | `100` |
| `n_max_gen` | Maximum number of generations before termination. | `1000` |
| `n_max_evals` | Maximum number of fitness evaluations before termination. | `1e14` |
| `sampling` | Method used to generate the initial population. The estimate-based sampling method requires work and currently underperforms random sampling. | `RANDOM` |
| `pop_size_incr_scalar` | Fraction by which `pop_size` and `n_offsprings` are increased when the number of optimal solutions exceeds a 'pop_size_incr_threshold'. | `0.1` |
| `pop_size_incr_threshold` | Fraction of the population that must be optimal solutions before triggering an automatic population size increase. Lower values trigger expansion earlier; higher values are more conservative. | `0.9` |
| `return_least_infeasible` | If no feasible solution is found, returns the solution with the smallest constraint violation. Disabling this is useful when strictly feasible solutions are required. | `True` |

### Separated NSGA-II

#### Description

Re-implements the above NSGA-II algorithm to optimise each site in the portfolio individually and then recombines the site solutions into portfolio solutions.

#### Limitations

Since portfolio level constraints (such as a portfolio CAPEX limits) are only applied as a filter when recombining the solutions, this method does not work well or at all with portfolio level constraints.

#### Hyperparameters

The hyperparameters are the same as those for NSGA-II. As the algorithm tackles each site individually, small population sizes will suffice.

### Separated NSGA-II x NSGA-II

#### Description

This algorithm aims to solve Separated NSGA-II's issues with portfolio CAPEX constraints.  
It chains the Separated NSGA-II and NSGA-II algorithms in sequence such that the solutions output by Separated NSGA-II are used to initialise the NSGA-II population.  
Even if the Separated NSGA-II method is unable to find feasible solutions (within budget), the NSGA-II method can use these as a better than random starting point (similar to using the heuristic based population initilisation method).  
This is especially useful for larger portfolios with more than 5 sites, where the NSGA-II algorithm may take time to converge towards the feasible search space.  
However, this can sometimes lead NSGA-II to collapse towards a local minima since the solutions provided by Separated NSGA-II are overwhelmingly better than any other random solution.

#### Hyperparameters

The hyperparameters are the same as those for NSGA-II.  
Different hyperparameters can be specified for each of Separated NSGA-II and NSGA-II.

### Bayesian

Only applicable to portfolio problems with a portfolio level CAPEX upper bound.

Portfolios are separated into multiple sub-portfolios, and the Bayesian optimiser's task is to optimise the distribution of CAPEX across these sub-portfolios. Hence, at each generation, the Bayesian optimiser proposes candidate CAPEX allocations. Each sub-portfolio is then optimised with the NSGA-II algorithm, and solutions are recombined together to generate portfolio solutions.
