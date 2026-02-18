# Introduction

We want to provide a renewable energy planning tool for our clients, showing not only the optimal combinations of interventions but also the order to install them in. Further, we want to provide a breakdown of the costs and benefits of each intervention. This isn’t trivial: there are interactions between components, where for example the energy and carbon saved by solar panels is affected by whether batteries are installed or not. 

This presents a problem, as we need to be able to state consistent and verifiable savings in funding proposals, backed up by real calculations without double counting. We can solve this problem by deciding on an order to install components and calculating the savings consistently according to that order. The order we will recommend is to install each component one-by-one based on what additional component saves the most money; this doesn’t necessarily mean that they must be physically installed in that order (for example, solar and batteries may physically be installed at the same time), but will often be similar to the physical ordering. 

This also means we can recommend ordering of components in subsequent years. It is helpful to know the optimum we’re working towards for this case: for example, we might recommend £50k of fabric improvements to a building accompanied by a £100k optimised heat pump. The unoptimized heat pump to suit the unimproved building might cost £120k. If the client had £120k in year one, we would recommend that they spend that on the £50k of fabric improvements first instead of either installing an unoptimized heat pump in year 1 which would be oversized in year 2, or an “optimal for year 2” heat pump which would be undersized for a year. 

# Worked Example
## Solar and Batteries

For an example site, we found an optimal solar array of 9.5kW and an accompanying 15 kWh battery with a total annual cost saving of £8,200. Presuming that we only had the budget to install them one at a time, what should we install first and why? If we install solar in year 1, it will save £3,400 in the first year, and then installing batteries in year 2 will boost this by an additional £4,800 to obtain the full benefit of £8,200 savings in year 2. If we install batteries first, it will save £5,500 in the first year, with the same combined savings of £8,200 in the second year after installing the solar panels. In this case we would recommend to install the batteries first and then the solar panels to maximise the savings as early as possible.  

<img width="739" height="685" alt="image" src="https://github.com/user-attachments/assets/f19ed78b-173b-415c-9f6e-0be850c11a7c" />

_Figure 1: An upgrade tree for the simple two component case. Savings due to an intervention are labelled along edges, and the best intervention path is highlighted in green._

All the possible combinations of improvements can be described by an "upgrade tree" as is shown in Figure 1. This is a simple case with only four possible states: No improvements, Solar, Batteries or Solar & Batteries.

## Ordering of Interventions
For some scenarios, interventions will depend on one another. For example, solar arrays might be limited by grid connections, or heat pumps might be limited by fabric improvements. This can be taken into account by the same process, where the available paths in the network are added or removed depending on components relying on one another. 

<img width="488" height="346" alt="image" src="https://github.com/user-attachments/assets/3fcfbdc9-8ae5-4ecb-91da-e1f2827f6f6e" />

_Figure 2: An upgrade tree where the heat pump can only be done after fabric. The orange colour of the heat pump node indicates that it's invalid, and there's no path to get there without installing fabric first._

An example of this is shown in Figure 2, where the heat pump is insufficient to heat the building without any fabric improvements. Our EPOCH software identifies a shortfall in heat supply (potentially meaning the heat pump can’t warm the building up to the requested thermostat temperature), and the improvement pathing algorithm correctly routes around it to recommend fabric first and heat pumps second. This methodology works for combined requirements, such as large heat pumps relying on new grid connections and fabric improvements both happening.

## Large Example

The improvement path networks and recommendation algorithms can cope with relatively large combinations of improvements for a single site, as shown in the large diagram in Figure 3. This shows the possible ways to install seven different interventions: solar panels, building fabric batteries, a tariff change, grid connection upgrades, heat pumps and new hot water cylinders. There are 128 different combinations of components with 1,680 different paths to go from "No interventions" to "All interventions". The path highlighted in green shows the optimal ordering to install components, which goes: 

* Solar Panels, saving £5,367 
* Building Fabric, saving £3,382 
* Batteries, saving £3,052 
* Tariff Change, saving £1,428 
* Grid Connection, saving £0 but enabling further upgrades 
* Heat Pump, saving £4,004 
* Hot Water Cylinder, saving £155 

<img width="1920" height="989" alt="image" src="https://github.com/user-attachments/assets/396a4257-ba67-4607-8a69-9e40dbb59208" />

_Figure 3: Upgrade tree for a large example site with 7 possible interventions. Blue nodes are valid combinations of assets, orange nodes are asset combinations that result in a shortfall in heat supply, and red nodes suffer from a shortfall in electrical supply._

# CAPEX Cutoffs
The total interventions to the large example site in the demonstration setup would cost £572,000. This may be more money than is reasonable to spend in a single round of funding. 
With the breakdown path we provided before, we can calculate the CAPEX and savings at each rung of the ladder to aid that funding and plan the order of installation. 
We’ve considered three different partial spending scenarios to demonstrate the algorithm:

1. Budget < £50k year 1, rest year 2, shown in Figure 4
  - Only change tariffs, and save the rest of the funding for other projects
2. Budget £175k, rest year 2, shown in Figure 5
  -Install solar panels, batteries and change tariff
3, Budget £300k, rest year 2, shown in Figure 6
  - Install solar panels, batteries, change tariff and arrange a grid connection upgrade ready for year 2.
<img width="1871" height="461" alt="image" src="https://github.com/user-attachments/assets/0859c681-0079-4c83-9ceb-21550003df7a" />

_Figure 4: A low budget scenario with <£50k available this year, with unaffordable interventions (nodes) greyed out. We recommend only changing tariffs as the batteries or hot water cylinders don't provide a good return on their own._

<img width="1881" height="467" alt="image" src="https://github.com/user-attachments/assets/a4d64f5e-99ba-438b-af5a-e76eb147216d" />

_Figure 5:A medium budget scenario with £175k available this year, where we recommend a combination of solar, batteries and a new tariff._

<img width="1961" height="988" alt="image" src="https://github.com/user-attachments/assets/414ee6a1-6e98-4fbf-9f99-ec54a18d75ff" />

_Figure 6: A high budget scenario with £300k available. This isn't enough to pay for both fabric upgrades and a heat pump, so unfeasible scenarios that would lead to a heat shortfall are marked orange. Here we recommend solar, batteries, tariff, and fabric._

We can then easily repeat the process if the funding is likely to come in multiple tranches, just by re-starting the optimisation algorithm from where we left off.
The exact ordering of components can change depending on the budget tranches available.
For example, consider a building where solar panels cost £50k (marginal saving £5k), batteries cost £50k (marginal saving 4k) and building fabric upgrades cost £100k (marginal saving £8k). If the client had a year 1 budget of £50k, we would recommend just solar to start. 
If the client had a year 1 budget of £100k, we would recommend solar and batteries in that year, but if the client had a budget of £150k then we would recommend solar and fabric in year 1, with batteries to follow in a later year.
This is because if the next best intervention is expensive, it might still make sense to spend some of the budget now to start making savings on less good (but still useful) interventions.

# Using EPOCH for this

This feature isn't directly supported in EPOCH or the surrounding services, but can be implemented reasonably easily in a notebook.
To do so, run an optimisation for your site to get a final set of recommended components such as heat pumps, solar panels and batteries.
Then, generate scenarios for each of the 2^N scenarios containing every possible set of those components.
It may be helpful to generate these in tiers: all scenarios with one change, all scenarios with two changes, and so on.
Simulate each of these scenarios and get their CAPEX and cost savings, and store those.

Create a graph (I use networkx) of the upgrades with scenarios being nodes and edges representing valid transitions of adding one component.
A node in a tier with M components will have 2^{M+1} edges going upwards, and the weights of those edges should be the cost (or carbon, or whatever) of making that change.
Then start from the bottom edge and traverse the graph to the top making the greediest decision for cost saving at each step.