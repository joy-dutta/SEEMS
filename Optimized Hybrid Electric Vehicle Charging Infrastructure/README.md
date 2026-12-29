# User-Centric Optimized Hybrid EV Charging Infrastructure: A Stackelberg Game-Based Solution

**Authors:** J. Dutta, Z. Husain, R. Mizouni, S. Singh, T. H. M. El-Fouly, H. Otrok.  
**Status:** Sustainable Energy, Grids and Networks, major revision; submitted June 2026.

## How this connects to SEEMS

This is the starting point for SEEMS: fixed stations provide everyday charging capacity, while mobile charging vehicles can bring extra capacity to places that are busy at particular times. But adding a mobile charger does not automatically make it useful to drivers. We start by studying both sides of the decision: what the operator can offer and what drivers would actually choose.

## What we do in this study

We model a charging operator that decides where to send mobile chargers and what price to offer. Drivers then choose among feasible options based on price, travel distance and expected waiting time. This order, in which the operator makes an offer and drivers respond, is the idea behind the Stackelberg model. We use simulation to compare how different fixed and mobile charging configurations serve demand.

![A busy fixed station, mobile charging support, and a driver comparing price, distance and wait.](figures/research_overview.png)

*Mobile chargers can add capacity at an eligible meeting point. Drivers choose whether to use it, which changes where demand goes.*

## Why it matters in practice

Imagine a campus where charging queues build up when the working day ends. Dispatching a mobile charger to a nearby meeting point could give drivers another option, but a long detour or a high price could leave the mobile charger underused while the queue remains. The model lets planners explore those trade-offs before spending money on a larger mobile fleet or more fixed ports. It helps frame where and when to investigate temporary capacity instead of assuming that every busy site needs the same response. The evidence comes from simulated demand, not a field deployment.

## Paper companion

[Stackelberg companion repository](https://github.com/joy-dutta/hybrid-ev-charging-stackelberg). Use this companion to compare fixed and mobile fleets, trace a dispatch decision, or run an experiment on the same synthetic requests. It includes the simulator, inputs, saved results and run instructions. This companion requires authorized GitHub access.

## Documents and simulation videos

- [Model and appendix](documents/README.md): see how the simulator represents dispatch, prices and charging choices, and find the paper's supplementary material.
- [Simulation videos](simulation-videos/README.md): follow arrivals, cumulative assignments and mobile deployments over a simulated shift.

[Back to SEEMS](../README.md)

## How to Cite

**Cite the paper** when referring to the research contribution, methods, framework, or findings.

> J. Dutta, Z. Husain, R. Mizouni, S. Singh, T. H. M. El-Fouly, and H. Otrok, "User-Centric Optimized Hybrid EV Charging Infrastructure: A Stackelberg Game-Based Solution," *Sustainable Energy, Grids and Networks* (Elsevier). **Status:** Under major revision.

Use the final published citation once it becomes available.

**Cite the companion repository** when using the supporting materials for this study. The reference below identifies the paper's companion rather than the SEEMS project as a whole.

> J. Dutta, Z. Husain, R. Mizouni, S. Singh, T. H. M. El-Fouly, and H. Otrok, "User-Centric Optimized Hybrid EV Charging Infrastructure: A Stackelberg Game-Based Solution: paper companion," GitHub repository, 2026. Available: [https://github.com/joy-dutta/hybrid-ev-charging-stackelberg](https://github.com/joy-dutta/hybrid-ev-charging-stackelberg).

```bibtex
@misc{hybrid_ev_charging_stackelberg_repo,
  author       = {Dutta, Joy and Husain, Zainab and Mizouni, Rabeb and Singh, Shakti and El-Fouly, Tarek H. M. and Otrok, Hadi},
  title        = {{User-Centric Optimized Hybrid EV Charging Infrastructure: A Stackelberg Game-Based Solution: paper companion}},
  howpublished = {\url{https://github.com/joy-dutta/hybrid-ev-charging-stackelberg}},
  year         = {2026},
  note         = {Accessed: <month> <year>}
}
```
