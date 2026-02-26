EPOCH can perform multi-objective optimisation to identify scenarios that jointly maximise cost and carbon savings, and to explore the trade-offs between them.

This page explains how to configure and run optimisation tasks in EPOCH to find asset combinations (e.g. solar PV, heat pumps, batteries) that best balance cost and carbon outcomes. It covers required configuration settings (ranges, objectives and constraints) and the optimisation algorithms available.

## Site Ranges

The key input to the optimiser is the "Site Range", which is the [range of potential assets](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/Site-Range-Parameters) you might want to consider and the sizes thereof.
For example, you might want to install solar panels but not know how much, so you'd select a site, add Solar Panels, and add a range between 1 and 100 kWp with a step size of 0.5 kWp (representing a single extra panel). EPOCH would then step over 1 kWp, 1.5 kWp, 2.0 kWp, ..., 99.5 kWp, 100 kWp to find the best size for you in terms of cost and carbon savings (for example, it might be 12 kWp on this aspect).

Where you have multiple ranges available, such as heat pumps between 1 kWth and 10 kWth and solar panels between 1 kWp and 10 kWp, EPOCH will look at all possible combinations to find a holistic view of what's best -- for example, it might find a 6 kWth heat pump and 9 kWp solar panels works best for your site if you want to save carbon.

## Objectives

All [metrics output by the simulator](https://github.com/Elemental-Power-Ltd/EPOCH/wiki/EPOCH-Outputs) can be set as objectives for optimisation. 
A single or multiple objectives can be selected. If a single objective is selected, at most one solution will be returned. If multiple objectives are selected, a list of Pareto optimal solutions will be returned.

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

EPOCH supports multiple optimisation algorithms, each suited to different problem sizes and computational budgets. These all use genetic algorithms, at least as a fundamental building block, which allows us to traverse the search space efficiently. We describe each of the four approaches in a bit more detail in separate subsections below. 

If you are looking to optimise with respect to a single objective (e.g. maximising CO2e emissions savings for a given upper limit on CAPEX spend), then we recommend using NSGA-II, which is a particular class of genetic algorithm.

For multi-objective optimisation problems, most of these algorithms involve the iterative construction and combination of multiple Pareto fronts. The size of these Pareto fronts and the computational burden associated with their combination, increases exponentially as we increase the scale of the optimisation problem, which can result in memory issues.

The size of a Pareto front is affected by the choice and number of objectives and constraints, as well as the dimension, range and resolution of the asset search space. As a result, it is difficult to make strong recommendations. However, we broadly recommend the following choice of algorithms.

For bi-objective optimisation problems without a portfolio CAPEX constraint, we recommend using:
* NSGA-II if there are 10 or fewer sites
* Separated NSGA-II if there are more than 10 sites

For bi-objective optimisation problems with a portfolio CAPEX constraint, it is recommended to use:  
* NSGA-II if there are 5 or fewer sites
* Separated NSGA-II x NSGA-II if there are 6 to 10 sites
* Pseudo-Bayesian if there are more than 10 sites

For optimisation problems with more than two objectives, we recommend first trying NSGA-II or Pseudo-Bayesian optimisation.

If you find that your optimisation tasks are taking a while to converge (> 1 hour), consider the following approach:
1. Reduce the granularity of your site ranges and use the results to identify promising regions of the search space.
2. Refine the search space and run a more granular optimisation to improve solution quality.

### NSGA-II

#### Description

This is a straightforward implementation of NSGA-II, a population-based genetic algorithm that is popular in energy system optimisation problems. In short, genetic algorithms propagate — or evolve — a diverse population of solutions toward a Pareto-optimal front, by using a combination of *selection*, *crossover* and *mutation* moves to mimic natural selection. 

This version of NSGA-II treats the collection of all possible combinations of energy upgrades *over the entire portfolio* as a single search space, and optimises over this directly.

#### Limitations

NSGA-II has inherent memory limitations that become pronounced for large populations and high-dimensional objective spaces. In particular, the non-dominated sorting and selection step compares dominance relations across all solutions (population & offspring). The memory footprint of this step grows rapidly with population size, number of offspring, number of objectives and non-dominated solutions (Pareto optimal). This growth can lead to out-of-memory errors. To ensure stable execution, we cap the combined population size (pop_size + n_offsprings) at 10,000.  

While this safeguard prevents excessive memory usage, it also introduces a limitation for problems with very large Pareto fronts. When the true Pareto front contains more than approximately 5,000 solutions, NSGA-II will begin to underperform, as the algorithm lacks sufficient population capacity to preserve diversity. Since diversity maintenance is critical for forward exploration in multi-objective optimisation, this constraint can reduce solution quality in such large-front scenarios. Hence, why we recommend only using the NSGA-II algorithm for bi-objective problems with fewer than 10 sites.

#### Hyperparameters

| Name | Description | Default |
|------|-------------|---------|
| `pop_size` | Size of the population maintained at each generation. Larger populations improve diversity and Pareto front coverage but increase computational cost; smaller populations run faster but may converge prematurely. | `256` |
| `n_offsprings` | Number of offspring generated through crossover at each generation. Higher values improve exploration and convergence speed, while lower values reduce computational requirements. | `128` |
| `prob_crossover` | Probability of applying crossover between two parents. Higher values encourage exploration, while lower values emphasize exploitation. | `0.2` |
| `n_crossover` | Number of crossover points used during recombination. Higher values encourage exploration, while lower values emphasize exploitation. | `2` |
| `prob_mutation` | Probability of applying mutation to each offspring. Higher values encourage exploration, while lower values emphasize exploitation. | `0.8` |
| `std_scaler` | Scales the standard deviation of the mutation’s normal distribution. Larger values lead to more aggressive mutations, useful early in optimisation; smaller values support fine local search later on. | `1.0` |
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

This is an implementation of the NSGA-II algorithm that separately attacks the search space for each individual site in the portfolio. The resulting site-specific Pareto fronts are then combined to give a Pareto-optimal set of solutions for the full portfolio.

#### Limitations

This method should not be used when there are portfolio-level constraints, such as an upper limit on CAPEX spending across the whole portfolio, as these constraints introduce coupling between sites. 

Suppose we have a two-site portfolio with CAPEX spend limited over the whole portfolio, but with no preference on how the CAPEX is split across the two sites. The viability (and therefore the optimality) of an upgrade scenario for one site is critically dependent on the proposed upgrades for the other site, and so we cannot simply divide and conquer.

#### Hyperparameters

The hyperparameters are the same as those for NSGA-II, but keep in mind the fact that the algorithm tackles each site individually (i.e. increasing the number of sites in the portfolio shouldn't require a modification of the hyperparameters).

### Separated NSGA-II x NSGA-II

#### Description

This algorithm aims to solve the issues faced by Separated NSGA-II with portfolio CAPEX constraints.

The method chains the Separated NSGA-II and NSGA-II algorithms in sequence, such that the solutions output by Separated NSGA-II are used to initialise the NSGA-II population.

Even if the Separated NSGA-II method is unable to find feasible solutions (e.g. solutions that do not respect a portfolio-level CAPEX budget), the NSGA-II method can use these infeasible solutions as a starting point. This is similar to using the heuristic-based population initialisation method.

This approach is especially useful for larger portfolios with more than 5 sites, where the NSGA-II algorithm may take time to converge towards the feasible search space.

#### Limitations
This method may be susceptible to providing solutions in a local minimum of the search space. The initialising solutions provided by Separated NSGA-II are often a significant improvement over other solutions in the feasible search space for the portfolio, and so effective exploration of this search space can be difficult to achieve.

#### Hyperparameters

The hyperparameters are the same as those for NSGA-II.  

Different hyperparameters can be specified for each of the Separated NSGA-II and NSGA-II components.

### Pseudo-Bayesian Optimisation

#### Description

This algorithm was developed in hopes of extending the service's limitations past those imposed by NSGA-II's memory constraints.

The problem is re-formulated as a CAPEX budget allocation problem. Portfolios are separated into multiple sub-portfolios, and we address the resulting hierarchical optimisation problem. Within each sub-portfolio, the task is to optimise the choice of energy upgrades (as usual), given some specified upper limit on CAPEX spend for that sub-portfolio. There is then an overarching optimisation problem that seeks to find the optimal distribution of portfolio CAPEX across all sub-portfolios. 

The top-level optimiser uses the machinery of Bayesian optimisation, although it does not fall neatly into the traditional BO specification; we therefore refer to this as pseudo-Bayesian optimisation. 

At each generation, our pseudo-Bayesian optimiser proposes candidate CAPEX allocations for each sub-portfolio. NSGA-II is then used to find Pareto fronts for each sub-portfolio at their respective CAPEX limit. The solutions are then combined together into portfolio solutions and returned to the top-level pseudo-Bayesian optimiser.

#### Limitations

Unfortunately, this algorithm is affected by the same inherent memory limitations as NSGA-II. During the combination of sub-portfolio Pareto fronts, dominance relations across all solutions must be compared. To avoid out-of-memory issues, this is performed in batches. For very large portfolios (> 15), the combination phase can take a significant amount of time. Hence, convergence is no longer an issue, but runtime is.

#### Hyperparameters

| Name | Description | Default |
|------|-------------|---------|
| `n_per_sub_portfolio` | Number of sites included in each sub-portfolio. Increasing this puts more emphasis on the embedded NSGA-II methods; reducing this puts more emphasis on the Bayesian optimisation machinery. | `3` |
| `n_generations` | Number of Bayesian optimisation generations to run. | `10` |
| `batch_size` | Number of evaluations performed per generation. | `1` |
| `n_initialisation_points` | Number of initial evaluations used to bootstrap the surrogate model. Increasing this improves early model quality and stability; fewer points speed up startup but may lead to noisier early decisions. | `5` |
| `num_restarts` | Number of restarts used when optimising the acquisition function. Higher values reduce the risk of converging to poor local optima at the cost of additional computation. | `10` |
| `raw_samples` | Number of random samples used to initialise acquisition function optimisation. Larger values improve global coverage of the search space; smaller values reduce optimisation overhead. | `512` |
| `mc_samples` | Number of Monte Carlo samples used to estimate the acquisition function. Increasing this improves estimation accuracy but raises computational cost. | `128` |
| `NSGA2_param` | Hyperparameters for the NSGA-II optimiser used within the Bayesian workflow. | `pop_size=128, n_offsprings=64` |

#### A Brief Look at the Maths of BO
This section explains why the pseudo-BO approach is not a strict implementation of Bayesian optimisation, despite using much of its machinery. Central to Bayesian optimisation is the use of a probabilistic surrogate model. Given an optimisation problem without an explicit functional form, BO places a Gaussian process prior over the unknown function and updates this to a posterior as input-output pairs are sequentially observed. The machinery of Bayesian optimisation is designed so that evaluations of the unknown function are sequentially concentrated in regions of the input space associated with improved objective values.

For our portfolio optimisation problem, we are looking to find the split of CAPEX across sub-portfolios/sites that leads to the optimal portfolio-level Pareto front -- e.g. the set of scenarios that jointly maximises CO2e savings and NPV. Strictly speaking then, our ‘unknown function’ is a set-valued mapping from inputs (CAPEX distribution across sub-portfolios) to outputs (a portfolio-level Pareto-front, containing many Pareto-optimal solutions). As a result, it would not be accurate to consider this approach to be ‘true’ Bayesian optimisation -- we cannot use the standard surrogate models (i.e. Gaussian processes) to construct a coherent probabilistic model of our unknown *set-valued* function. 

We can, however, use the machinery of Bayesian optimisation as a sequential design strategy to explore CAPEX allocations that generate superior trade-offs. The surrogate therefore guides search toward regions of the allocation space that yield improved Pareto fronts, even though it does not represent a full probabilistic model over the fronts themselves. We have found that this pseudo-Bayesian optimisation approach allows us to consider portfolios with more sites than we would manage using only NSGA-II. Moreover, for small portfolios where direct comparison of NSGA-II against this pseudo-BO approach is possible, we have found that the two approaches return similar guidance for the optimal CAPEX split. 

It should be possible to get around the complication presented by the set-valued nature of the portfolio optimisation problem. Instead of trying to approximate the mapping from CAPEX split to a portfolio-level Pareto front, we could consider the function that takes CAPEX split and some weight parameter w as inputs and returns the optimal value of a weighted combination of objectives, $w\cdot\text{CO2e} + (1-w)\cdot\text{NPV}$. 

This would give an objective function with two inputs and a single output, effectively giving us a single point on the Pareto front for each choice of w. Applying Bayesian optimisation in this setting would be straightforward and more directly aligned with standard BO methodology.

However, this reformulation introduces practical trade-offs, which we discuss below.

### Research Bayesian

#### Description

As mentioned above, the pseudo-Bayesian approach is so-called as it uses the machinery of BO without satisfying the technical requirements. We have therefore been developing an alternative approach that does satisfy the technical requirements of Bayesian optimisation, and we detail this approach here. 

We take the same hierarchical setup detailed in the above description of pseudo-BO. For each sub-portfolio, we scalarise the multi-objective optimisation problem: rather than finding a Pareto front of solutions that manage the trade-off between multiple objectives, we perform single-objective optimisation for a scalar combination $F$ of the $k$ objectives:

$F(x) = \sum_{i=1}^{k} (w_i \cdot f_i(x)).$

Hence, on top of controlling the CAPEX budget for each sub-portfolio, the top-level optimisation algorithm is used to explore different weight vectors $w=(w_1,...,w_k)$.

#### Drawbacks

The reformulation of the sub-portfolio optimisation problem from multi-objective optimisation to a scalarised problem allows us to use a valid implementation of Bayesian optimisation for the overarching optimisation of the portfolio constraint. It also introduces some practical tradeoffs, however. 

For the top-level optimisation problem, exploration of the augmented input space (which now includes the weight vector $w$) requires significantly more evaluations to obtain a full portfolio-level Pareto front. This is because each time we run the sub-portfolio optimisations, we get only a single point (after 'recombination') on the portfolio-level Pareto front. Since this reduction in output is not achieved with commensurate computational savings, the resulting convergence time is often too great for this approach to be of practical use. 

It’s also worth noting that, as a result of converting the sub-portfolio optimisation method from MOO to a scalarised version, we remove much of the benefit of using NSGA-II — namely, the ability to maintain and return a diverse population of solutions.

#### Hyperparameters

The Research algorithm shares the same hyperparameters as the Pseudo-Bayesian algorithm.




