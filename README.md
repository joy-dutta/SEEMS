# SEEMS: Smart Efficient Energy Management System for Charging Stations Infrastructure

## Overview

When drivers arrive faster than fixed stations can charge them, a mobile charger can bring extra capacity to where it is needed. SEEMS starts with **hybrid EV charging: fixed charging stations and mobile charging vehicles working together**. The research asks how to use that capacity well, how AI can assist without overriding operating constraints, and what people and institutions need to verify before relying on AI-assisted decisions.

![Fixed charging stations and mobile charging vehicles form hybrid EV charging. Five connected contributions progress from infrastructure optimization to verification debt.](figures/seems_research_journey.png)

*Read the figure from top to bottom: optimize charging capacity, coordinate it with agentic AI, enforce safety and privacy, extend the architecture to collaborative edge services, and make the work of verification visible. This is a research progression, not publication order or a deployed control pipeline.*

## Papers

| Study | Venue and status | Explore the research |
|---|---|---|
| [User-Centric Optimized Hybrid EV Charging Infrastructure: A Stackelberg Game-Based Solution](https://github.com/joy-dutta/hybrid-ev-charging-stackelberg) | Sustainable Energy, Grids and Networks, major revision | [Where should mobile chargers go?](Optimized%20Hybrid%20Electric%20Vehicle%20Charging%20Infrastructure/README.md) |
| [Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles](https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging) | IEEE Network, published; [article](https://doi.org/10.1109/MNET.2026.3693605) | [How can AI coordinate fixed and mobile chargers?](Agentic%20AI%20for%20Dynamic%20EV%20Charging/README.md) |
| [Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination](https://github.com/joy-dutta/guardrailed-agentic-edge-ev-charging) | Applied Energy, submitted | [What can AI decide, and what stays private?](Guardrailed%20Agentic%20Edge%20Intelligence%20for%20EV%20Charging/README.md) |
| [Edge LLMs Meet Agentic and Collaborative AI: A Layered Framework with Distributed Intelligence and Human Oversight](https://github.com/joy-dutta/edge-llms-collaborative-ai) | IEEE Open Journal of the Computer Society, under review | [How can local AI agents work together?](Edge%20LLMs%20and%20Collaborative%20AI/README.md) |
| [Verification Debt in AI-Assisted Production: Vibe Coding, Institutional Responsibility, and the Hidden Work of Generative AI Adoption](https://github.com/joy-dutta/verification-debt-ai-production) | IEEE Access, under review | [Who does the checking when AI speeds up the work?](Verification%20Debt%20in%20AI-Assisted%20Production/README.md) |

## How the papers connect

Picture a driver arriving at a fixed charging station after work and finding every port occupied. An operator could send a mobile charging vehicle to a nearby meeting point, but the extra capacity helps only if drivers can get there and are willing to use it. The first study looks at where to send the mobile charger, what price to offer, and how drivers respond when they weigh price, travel and waiting time. (Paper 1)

Now suppose more drivers arrive and the queues change. A driver wants to know why a mobile charger is being recommended instead of another fixed station, and the operator wants to know whether a dispatch is worth the trip. The IEEE Network study explores how an AI coordinator can use driver preferences and operator priorities to recommend and explain a choice, while the underlying simulator still decides which options are feasible. (Paper 2)

Then a charger goes out of service just as demand rises. A clear explanation is useful, but it cannot make an unavailable port work or give a mobile charger more battery capacity. The guardrailed study gives deterministic checks the final say on what can be offered, and lets the vehicle consider the driver's private preferences locally when choosing among feasible options. (Paper 3)

That split between local decisions, shared coordination and oversight is useful beyond charging. In a smart building, for example, a local device may understand what occupants are asking for, but several devices may need to coordinate before acting, and some decisions belong with a person. The collaborative edge study turns those roles into a conceptual architecture that can also be considered in healthcare, city services and education. (Paper 4)

As AI use spreads, the work of checking its outputs can grow faster than the time people have to do it. A charging operator may need to review thousands of recommendations or transaction records, while a school may need to check AI-generated teaching materials and a software team may need to review generated code. The last paper calls the work that builds up when outputs are accepted before they are checked **verification debt**. It asks who verifies the work, what evidence they need, and who remains accountable when something goes wrong. (Paper 5)

Each paper page explains its contribution to SEEMS and links to a separate companion repository. Code, inputs, results and reproduction instructions are maintained with the relevant paper where applicable. A private companion requires authorized GitHub access; a paper and its code release can have different availability dates.

## Leading research outcomes from SEEMS (published and unpublished)

Dr. Joy Dutta is the lead author of the five papers below. They are listed in the same order as the research story above, with the publication or review status at the end of each reference.

<a id="guides-and-simulation-examples"></a>
<a id="existing-material"></a>
<a id="key-features"></a><a id="model-and-simulation-summary"></a><a id="note"></a><a id="technology-stack"></a><a id="use-cases"></a><a id="project-update"></a>

1. J. Dutta, Z. Husain, R. Mizouni, S. Singh, T. H. M. El-Fouly, and H. Otrok, "[User-Centric Optimized Hybrid EV Charging Infrastructure: A Stackelberg Game-Based Solution](https://github.com/joy-dutta/hybrid-ev-charging-stackelberg)," *Sustainable Energy, Grids and Networks* (Elsevier). **Status:** Under major revision.
2. J. Dutta, "[Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles](https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging)," *IEEE Network*, vol. 40, no. 6, pp. 105-114, Nov. 2026, [doi: 10.1109/MNET.2026.3693605](https://doi.org/10.1109/MNET.2026.3693605). **Status:** Published.
3. J. Dutta, Z. Husain, R. Mizouni, S. Singh, H. Otrok, and T. H. M. El-Fouly, "[Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination](https://github.com/joy-dutta/guardrailed-agentic-edge-ev-charging)," *Applied Energy*. **Status:** Submitted (Under Review).
4. J. Dutta, R. Mizouni, S. Singh, H. Otrok, and T. H. M. El-Fouly, "[Edge LLMs Meet Agentic and Collaborative AI: A Layered Framework with Distributed Intelligence and Human Oversight](https://github.com/joy-dutta/edge-llms-collaborative-ai)," *IEEE Open Journal of the Computer Society*. **Status:** Under review.
5. J. Dutta, R. Mizouni, S. Singh, H. Otrok, and T. H. M. El-Fouly, "[Verification Debt in AI-Assisted Production: Vibe Coding, Institutional Responsibility, and the Hidden Work of Generative AI Adoption](https://github.com/joy-dutta/verification-debt-ai-production)," *IEEE Access*. **Status:** Under review.

<a id="role-in-agentic-ai-for-hybrid-ev-charging"></a><a id="proof-of-concept-experiment-used-in-the-ieee-network-article"></a><a id="controller-modes-compared"></a><a id="what-ev-satisfaction-means"></a><a id="extended-evaluation-for-the-paper-revision"></a><a id="repository-documents-for-reviewers"></a><a id="what-this-repository-does-not-claim"></a><a id="reproducibility-and-current-contents"></a>

## How to Cite

Use the citation below when referring to SEEMS as a project or using the hub's shared documentation or figures. To cite an individual paper, use the reference above and follow its paper page to the companion repository for paper-specific citation details.

> J. Dutta, Z. Husain, R. Mizouni, S. Singh, T. H. M. El-Fouly, and H. Otrok,
> "SEEMS: Smart Efficient Energy Management System for Charging Stations Infrastructure,"
> GitHub repository, 2026. Available: [github.com/joy-dutta/SEEMS](https://github.com/joy-dutta/SEEMS).

```bibtex
@misc{SEEMS_repo,
  author       = {Dutta, Joy and Husain, Zainab and Mizouni, Rabeb and Singh, Shakti and El-Fouly, Tarek H. M. and Otrok, Hadi},
  title        = {{SEEMS}: Smart Efficient Energy Management System for Charging Stations Infrastructure},
  howpublished = {\url{https://github.com/joy-dutta/SEEMS}},
  year         = {2026},
  note         = {Accessed: <month> <year>}
}
```
