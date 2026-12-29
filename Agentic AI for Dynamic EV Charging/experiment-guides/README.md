# Guides to the IEEE Network charging experiment

A driver may want the fastest charge, while the operator wants to avoid sending a truck unnecessarily. Both priorities matter, but the simulator first checks which options can actually serve the request.
The plain-language guide follows that decision and explains what to look for in the results.
The technical recreation guide gives the equations, controller modes and settings behind those decisions.
To run the experiment rather than just read about it, use the public companion for the simulator, saved outputs and offline replay.

| File | What you can use it for |
|---|---|
| [`AGENTIC_EXPERIMENT_GUIDE_EASY_READ.pdf`](AGENTIC_EXPERIMENT_GUIDE_EASY_READ.pdf) | Start here for the charging scenario, driver and operator choices, and how to read the comparisons. |
| [`AGENTIC_EXPERIMENT_RECREATION_TECHNICAL_GUIDE.pdf`](AGENTIC_EXPERIMENT_RECREATION_TECHNICAL_GUIDE.pdf) | Check the assumptions, queues, charging-option calculations, controller settings and output definitions used in the IEEE Network experiment. |

The [public IEEE Network companion](https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging) provides the executable simulator. Its [reproduction guide](https://github.com/joy-dutta/agentic-ai-dynamic-ev-charging/blob/main/docs/reproduction.md) shows how to verify and replay the saved results without an API key.

[Back to the IEEE Network paper](../README.md)
