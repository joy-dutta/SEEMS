# Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination

**Authors:** J. Dutta, Z. Husain, R. Mizouni, S. Singh, H. Otrok, T. H. M. El-Fouly.  
**Status:** Submitted to *Applied Energy*, June 2026.

## How this connects to SEEMS

This work takes explainable coordination a step further. It asks what AI may propose when a fixed station loses a port, the grid restricts power, or emergency EVs arrive. A fine-tuned operator agent reasons over the situation, but deterministic rules govern feasibility and fallback. A separate EV-side decision process uses the driver's private preference with the operator's feasible options.

![A guardrailed operator proposes actions and the EV-side LLM processes private driver intent separately.](figures/research_overview.png)

*The operator and EV have different roles. The operator checks which options the system can offer; the EV can use private driver intent to choose among them.*

## Why it matters in practice

A charging service can be more responsive to a disruption without treating an AI suggestion as an executable command. Keeping raw preferences out of the operator payload can also limit what drivers need to disclose. The evidence is a simulation and a focused intent study, not a field safety or privacy guarantee.

## Paper companion

[Guardrailed agentic edge EV charging companion repository](https://github.com/joy-dutta/guardrailed-agentic-edge-ev-charging). The private companion preserves the original evidence and figures and adds the simulator, archived experiments, training data and offline verification instructions. Public access is planned after acceptance and release approval.

[Back to SEEMS](../README.md)
