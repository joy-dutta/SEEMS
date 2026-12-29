# Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles

**Author:** J. Dutta.  
**Status:** Published in *IEEE Network*, vol. 40, no. 6, pp. 105-114, November/December 2026. [IEEE Xplore article via DOI](https://doi.org/10.1109/MNET.2026.3693605).

## How this connects to SEEMS

The first SEEMS study asks how to use fixed and mobile charging capacity together. This IEEE Network study picks up when a driver needs a recommendation and the operator has to respond to changing queues and available chargers. It adds a way for AI to help coordinate those decisions and explain them without taking over the controls.

## What we do in this study

We use a simulator to examine how an AI coordinator can turn driver preferences and operator priorities into a recommendation. The simulator establishes which choices are possible based on factors such as charger availability and battery capacity. The coordinator selects from those choices and explains the trade-off. A proof of concept compares bounded AI-assisted coordination with deterministic approaches under routine and stressed conditions.

![The simulator checks feasibility before an AI coordinator selects and explains a charging option.](figures/research_overview.png)

*The simulator checks queues, travel, battery and availability. The AI selects and explains an option from the feasible set.*

## Why it matters in practice

A driver told to use a mobile charger instead of the nearest fixed station has a fair question: why take the detour? A useful answer might be that the fixed station has a long queue and the mobile option is expected to start charging sooner even after travel. The operator, in turn, may prefer to keep a mobile charger available if a fixed port will free up soon. An explanation makes that trade-off visible so the recommendation can be checked and challenged. The article tests this idea in a simulator; it does not give the AI direct control of chargers.

## Paper companion

[IEEE Network reproducibility repository](https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging). The public companion contains the simulator, seeds used in the study, saved results, and instructions for offline replay of the published comparison without an API key.

## Experiment guides

[Read the plain-language and technical guides](experiment-guides/README.md) to follow a charging decision, check the equations and settings, or find the public companion for offline replay.

[Back to SEEMS](../README.md)

## How to Cite

**Cite the paper** when referring to the research contribution, methods, framework, or findings.

> J. Dutta, "Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles," *IEEE Network*, vol. 40, no. 6, pp. 105-114, Nov. 2026, [doi: 10.1109/MNET.2026.3693605](https://doi.org/10.1109/MNET.2026.3693605). **Status:** Published.

**Cite the companion repository** when using the supporting materials for this study. The reference below identifies the paper's companion rather than the SEEMS project as a whole.

> J. Dutta, "Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles: paper companion," GitHub repository, 2026. Available: [https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging](https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging).

```bibtex
@misc{agentic_ai_dynamic_ev_charging_repo,
  author       = {Dutta, Joy},
  title        = {{Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles: paper companion}},
  howpublished = {\url{https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging}},
  year         = {2026},
  note         = {Accessed: <month> <year>}
}
```
