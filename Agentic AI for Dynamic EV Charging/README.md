# Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles

**Author:** J. Dutta.  
**Status:** Published in *IEEE Network*, vol. 40, no. 6, pp. 105-114, November/December 2026. [IEEE Xplore article via DOI](https://doi.org/10.1109/MNET.2026.3693605).

## How this connects to SEEMS

The optimization study asks how to use fixed and mobile chargers. This paper asks how agentic AI can coordinate those resources around driver preferences and operator priorities, while the simulator still determines which options are feasible. It studies how to make the decision understandable without giving the AI direct control of chargers.

![The simulator checks feasibility before an AI coordinator selects and explains a charging option.](figures/research_overview.png)

*The simulator checks queues, travel, battery and availability. The AI selects and explains an option from the feasible set.*

## Why it matters in practice

A driver may prioritize a short wait while the operator wants to avoid an unnecessary dispatch. A bounded coordinator can explain the trade-off in a recommendation without overriding a charger queue or battery limit. The article tests this idea in a simulator.

## Paper companion

[IEEE Network reproducibility repository](https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging). The public companion contains the simulator, original seeds, archived results, and instructions for offline replay of the published comparison without an API key.

[Back to SEEMS](../README.md)
