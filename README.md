# SEEMS: Smart Efficient Energy Management System for Charging Stations Infrastructure

## Overview

When drivers arrive faster than fixed stations can charge them, a mobile charger can bring extra capacity to where it is needed. SEEMS starts with **hybrid EV charging: fixed charging stations and mobile charging vehicles working together**. The research asks how to use that capacity well, how AI can assist without overriding operating constraints, and what people and institutions need to verify before relying on AI-assisted decisions.

![Fixed charging stations and mobile charging vehicles form hybrid EV charging. Five connected contributions progress from infrastructure optimization to verification debt.](figures/seems_research_journey.png)

*Read the figure from top to bottom: optimize charging capacity, coordinate it with agentic AI, enforce safety and privacy, extend the architecture to collaborative edge services, and make the work of verification visible. This is a research progression, not publication order or a deployed control pipeline.*

## Papers

| Study | Venue and status | Start here |
|---|---|---|
| User-Centric Optimized Hybrid EV Charging Infrastructure: A Stackelberg Game-Based Solution | Sustainable Energy, Grids and Networks, major revision | [Hybrid charging optimization](Optimized%20Hybrid%20Electric%20Vehicle%20Charging%20Infrastructure/README.md) |
| Agentic AI for Dynamic EV Charging: Explainable Coordination of Fixed Charging Stations and Mobile Charging Vehicles | IEEE Network, published; [article](https://doi.org/10.1109/MNET.2026.3693605) | [Agentic hybrid charging](Agentic%20AI%20for%20Dynamic%20EV%20Charging/README.md) |
| Guardrailed Agentic Edge Intelligence for Safe and Privacy-Preserving EV Charging Coordination | Applied Energy, submitted | [Guardrailed charging](Guardrailed%20Agentic%20Edge%20Intelligence%20for%20EV%20Charging/README.md) |
| Edge LLMs Meet Agentic and Collaborative AI: A Layered Framework with Distributed Intelligence and Human Oversight | IEEE Open Journal of the Computer Society, under review | [Collaborative edge intelligence](Edge%20LLMs%20and%20Collaborative%20AI/README.md) |
| Verification Debt in AI-Assisted Production: Vibe Coding, Institutional Responsibility, and the Hidden Work of Generative AI Adoption | IEEE Access, under review | [Verification debt](Verification%20Debt%20in%20AI-Assisted%20Production/README.md) |

## How the papers connect

The first study asks **where to send mobile chargers and what to charge**. The IEEE Network paper asks **how to explain and coordinate decisions** about fixed and mobile charging. The guardrailed study asks **what AI can decide safely and what information can stay with the driver**. The collaborative edge architecture generalizes the coordination question beyond charging. The verification debt review asks **who checks the outputs and remains responsible for them** once AI is used in production.

Each paper page explains its contribution to SEEMS and links to a separate companion repository. Code, inputs, results and reproduction instructions are maintained with the relevant paper where applicable. A private companion requires authorized GitHub access; a paper and its code release can have different availability dates.

## Existing material

<a id="key-features"></a><a id="model-and-simulation-summary"></a><a id="note"></a><a id="technology-stack"></a><a id="use-cases"></a><a id="project-update"></a>

- [Hybrid charging study](Optimized%20Hybrid%20Electric%20Vehicle%20Charging%20Infrastructure/README.md), [original appendix](Supplementary%20Appendix%20-%20Stackelberg%20Paper.pdf) and [SEEMS technical notes](Technical_Document_SEEMS.pdf).
- [EV arrivals](Video1_EV_Arrivals.mp4), [assignments](Video2_Assignments.mp4) and [full dynamics](Video3_FullDynamics.mp4).

<a id="role-in-agentic-ai-for-hybrid-ev-charging"></a><a id="proof-of-concept-experiment-used-in-the-ieee-network-article"></a><a id="controller-modes-compared"></a><a id="what-ev-satisfaction-means"></a><a id="extended-evaluation-for-the-paper-revision"></a><a id="repository-documents-for-reviewers"></a><a id="what-this-repository-does-not-claim"></a><a id="reproducibility-and-current-contents"></a>

- [IEEE Network study](Agentic%20AI%20for%20Dynamic%20EV%20Charging/README.md), [plain-language guide](AGENTIC_EXPERIMENT_GUIDE_EASY_READ.pdf) and [technical recreation guide](AGENTIC_EXPERIMENT_RECREATION_TECHNICAL_GUIDE.pdf).
- [Original repository README, preserved in full](project-history/README.original.md).

## How to Cite

For a paper, use the citation on its project page. To cite the project repository as a whole, see the [SEEMS citation and BibTeX](project-history/README.original.md#how-to-cite).
