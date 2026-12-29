# Edge LLMs Meet Agentic and Collaborative AI: A Layered Framework with Distributed Intelligence and Human Oversight

**Authors:** J. Dutta, R. Mizouni, S. Singh, H. Otrok, T. H. M. El-Fouly.  
**Status:** IEEE Open Journal of the Computer Society, under review; submitted February 2026.

## How this connects to SEEMS

In the charging studies, the vehicle handles some information locally, the operator coordinates shared resources, and checks limit what can be done. A similar division of work can help when several devices or services need to act together in other settings. This study takes that design question beyond charging: which decisions should stay local, which call for collaboration, and when should a person step in?

## What we do in this study

We propose a conceptual architecture that brings together edge large language models, agentic AI, distributed intelligence, collaborative AI and human oversight. Local models interpret context; agents decide what to do; distributed intelligence supports collective learning; and collaboration helps agents coordinate their actions. Human oversight gives people a defined role in reviewing or intervening when needed. We illustrate the design in a smart building and discuss how its roles could translate to healthcare, city services and education.

![A smart building illustrates local interpretation, agent decisions, distributed learning, collaboration and human oversight.](figures/research_overview.png)

*A smart building illustrates how edge devices, collaborating agents and people can have complementary roles.*

## Why it matters in practice

Imagine two rooms asking for more cooling while the building is trying to stay within a shared energy budget. A room's device can interpret what occupants need, but changing the cooling schedule without checking with other rooms could shift the problem elsewhere. A coordinated design lets local devices handle local context, agents reconcile competing needs, and a facilities manager review decisions that affect several rooms. The same questions about information sharing and decision authority arise in hospitals and schools. The paper is a design guide for thinking through those roles, not evidence of a deployed or benchmarked system.

## Paper companion

[Collaborative edge AI companion repository](https://github.com/joy-dutta/edge-llms-collaborative-ai). Use the framework guide to see which decisions stay local, which require agents to work together, and when a person should step in. The scenarios show how these roles could apply in buildings, healthcare, city services, and education. This companion requires authorized GitHub access.

[Back to SEEMS](../README.md)

## How to Cite

**Cite the paper** when referring to the research contribution, methods, framework, or findings.

> J. Dutta, R. Mizouni, S. Singh, H. Otrok, and T. H. M. El-Fouly, "Edge LLMs Meet Agentic and Collaborative AI: A Layered Framework with Distributed Intelligence and Human Oversight," *IEEE Open Journal of the Computer Society*. **Status:** Under review.

Use the final published citation once it becomes available.

**Cite the companion repository** when using the supporting materials for this study. The reference below identifies the paper's companion rather than the SEEMS project as a whole.

> J. Dutta, R. Mizouni, S. Singh, H. Otrok, and T. H. M. El-Fouly, "Edge LLMs Meet Agentic and Collaborative AI: A Layered Framework with Distributed Intelligence and Human Oversight: paper companion," GitHub repository, 2026. Available: [https://github.com/joy-dutta/edge-llms-collaborative-ai](https://github.com/joy-dutta/edge-llms-collaborative-ai).

```bibtex
@misc{edge_llms_collaborative_ai_repo,
  author       = {Dutta, Joy and Mizouni, Rabeb and Singh, Shakti and Otrok, Hadi and El-Fouly, Tarek H. M.},
  title        = {{Edge LLMs Meet Agentic and Collaborative AI: A Layered Framework with Distributed Intelligence and Human Oversight: paper companion}},
  howpublished = {\url{https://github.com/joy-dutta/edge-llms-collaborative-ai}},
  year         = {2026},
  note         = {Accessed: <month> <year>}
}
```
