# Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination

**Authors:** J. Dutta, Z. Husain, R. Mizouni, S. Singh, H. Otrok, T. H. M. El-Fouly.  
**Status:** Submitted to *Applied Energy*, June 2026.

## How this connects to SEEMS

The IEEE Network study shows how AI can help explain a charging recommendation. Here we ask a different question: who gets the final say when a recommendation affects real charging equipment or uses information a driver would rather keep private? This study gives those decisions distinct owners: the charging system checks what it can offer, and the vehicle can consider the driver's preferences locally.

## What we do in this study

We test a fine-tuned operator-side agent in simulated conditions such as charger outages, grid power limits and urgent charging requests. Deterministic guardrails check its proposals against rules for meeting points, mobile charger battery limits and waiting times, and govern fallback decisions. The vehicle receives feasible options from the operator and can use a separate local language model to interpret the driver's preference and choose among them. We evaluate the operator design in a weekday simulation and examine the local decision separately in a focused driver-intent study.

![A guardrailed operator proposes actions and the EV-side LLM processes private driver intent separately.](figures/research_overview.png)

*The operator and EV have different roles. The operator checks which options the system can offer; the EV can use private driver intent to choose among them.*

## Why it matters in practice

Suppose a fixed port goes offline while a driver needs a short stop for a personal reason. The operator needs to know which chargers are available and which alternatives meet the waiting-time and battery limits, but it does not need to know the driver's reason. The vehicle can use that reason locally, while the operator's rules block an infeasible suggestion and determine the fallback. This division gives operators a way to verify which actions were allowed without asking drivers to disclose their raw preferences. The evidence is a simulation and a focused intent study, not a field safety or privacy guarantee.

## Paper companion

[Guardrailed agentic edge EV charging companion repository](https://github.com/joy-dutta/guardrailed-agentic-edge-ev-charging). Use this companion to check the five-seed weekday comparison, follow individual driver choices, or reproduce the offline checks. It includes the simulator, synthetic training data and figure guides. This companion requires authorized GitHub access.

[Back to SEEMS](../README.md)

## How to Cite

**Cite the paper** when referring to the research contribution, methods, framework, or findings.

> J. Dutta, Z. Husain, R. Mizouni, S. Singh, H. Otrok, and T. H. M. El-Fouly, "Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination," *Applied Energy*. **Status:** Submitted (Under Review).

Use the final published citation once it becomes available.

**Cite the companion repository** when using the supporting materials for this study. The reference below identifies the paper's companion rather than the SEEMS project as a whole.

> J. Dutta, Z. Husain, R. Mizouni, S. Singh, H. Otrok, and T. H. M. El-Fouly, "Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination: paper companion," GitHub repository, 2026. Available: [https://github.com/joy-dutta/guardrailed-agentic-edge-ev-charging](https://github.com/joy-dutta/guardrailed-agentic-edge-ev-charging).

```bibtex
@misc{guardrailed_agentic_edge_ev_charging_repo,
  author       = {Dutta, Joy and Husain, Zainab and Mizouni, Rabeb and Singh, Shakti and Otrok, Hadi and El-Fouly, Tarek H. M.},
  title        = {{Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination: paper companion}},
  howpublished = {\url{https://github.com/joy-dutta/guardrailed-agentic-edge-ev-charging}},
  year         = {2026},
  note         = {Accessed: <month> <year>}
}
```
