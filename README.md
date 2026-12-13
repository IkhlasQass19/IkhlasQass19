# Ikhlas Qassimi

[2027 portfolio roadmap](ROADMAP.md)

**Application Software Engineer II at Oracle** · Casablanca, Morocco · Open to UK opportunities

I build Python services for agricultural forecasting and crop-health analysis. My work connects data pipelines with AI systems that query databases, retrieve evidence and call tools. I’m particularly interested in deciding which steps need a language model and which are better expressed in code. [Portfolio](https://ikhlasqass19.github.io/) · [LinkedIn](https://www.linkedin.com/in/ikhlasqassimi)

## Engineering at Oracle

I joined Oracle as a research intern in March 2024, became an Application Software Engineer I that September, and was promoted to Engineer II in October 2025.

- **Inference cost.** I reduced inference costs by approximately **35%** by moving repetitive steps into deterministic workflows and reserving model calls for decisions that required judgment.
- **Data ingestion.** In an automated ingestion experiment, I reduced the time to load regional agricultural data from **24 hours to approximately 10 minutes**.
- **Backend delivery.** I helped take agricultural forecasting capabilities from research through MVP and into production. My contributions included Python and FastAPI services, versioned Oracle SQL and PL/SQL migrations with Liquibase, and deployment support on Oracle Kubernetes Engine. Today I design MCP tools and retrieval integrations, secure APIs with OAuth 2.0 and JWT, and use OpenTelemetry to trace service behaviour.

## Selected personal projects

| Project | What you can inspect |
| --- | --- |
| **[FutureStack AI](https://github.com/IkhlasQass19/FutureStack-AI)** · Architecture simulation | Change the replica count in a ticketing system, replay the same workload and compare queueing, latency and cost. LangGraph coordinates the design review and SimPy runs the experiment. [Simulation code](https://github.com/IkhlasQass19/FutureStack-AI/blob/main/backend/futurestack/simulation.py) |
| **[RealityDiff AI](https://github.com/IkhlasQass19/RealityDiff-AI)** · Computer vision | Compare two captures of a scene and trace a reported move, addition or removal back to an object mask. The evaluation scores scene-level detection and object-level localisation separately. [Benchmark](https://github.com/IkhlasQass19/RealityDiff-AI/blob/main/evaluation/results/coco.md) |
| **[UrbanPulse AI](https://github.com/IkhlasQass19/UrbanPulse-AI)** · Predictive maintenance | Inspect a turbofan’s sensor history, its estimated remaining life and the readings behind its failure-risk score. The evaluation reports missed failures and false alarms on held-out engines. [Evaluation](https://github.com/IkhlasQass19/UrbanPulse-AI/blob/main/reports/fd001-evaluation.md) |
| **[DriftSense AI](https://github.com/IkhlasQass19/DriftSense-AI)** · Multivariate anomaly detection | Replay a held-out turbofan run where a joint sensor alert fired 28 cycles before simulated failure while every individual sensor stayed within its usual range. See how often the detector also raised early alarms across the test fleet. [Replay and detector comparison](https://github.com/IkhlasQass19/DriftSense-AI/blob/main/reports/results.md) |
| **[BioChem Atlas AI](https://github.com/IkhlasQass19/Biochem-atlas)** · Scientific machine learning | Compare a graph neural network with three baselines for predicting aqueous solubility on 111 held-out molecules. Inspect how related structures were grouped and how closely the predictions matched measurements. [Benchmark and split design](https://github.com/IkhlasQass19/Biochem-atlas/blob/main/docs/modeling.md) |

## Release engineering

**[ModelGuardian](https://github.com/IkhlasQass19/ModelGuardian)** follows drift detection through candidate evaluation, an operator-approved canary, and rollback. Its seeded reference workload illustrates the release lifecycle. The DriftSense AI roadmap plans a replay export that can supply a richer workload for a future integration. [Incident evidence](https://github.com/IkhlasQass19/ModelGuardian/blob/main/docs/incidents.md) · [DriftSense replay benchmark](https://github.com/IkhlasQass19/DriftSense-AI/blob/main/reports/results.md)

## Project demos

Application previews reviewed on **1 December 2026**. Select a picture to open the project, or choose **More views** for the desktop and mobile gallery.

| Project preview | Project preview |
| --- | --- |
| <a href="https://github.com/IkhlasQass19/FutureStack-AI"><img src="pics/demos/FutureStack-AI.png" width="420" alt="FutureStack AI application demo"></a><br>**[FutureStack AI](https://github.com/IkhlasQass19/FutureStack-AI)** · [More views](https://github.com/IkhlasQass19/FutureStack-AI/blob/main/docs/screenshots.md) | <a href="https://github.com/IkhlasQass19/RealityDiff-AI"><img src="pics/demos/RealityDiff-AI.png" width="420" alt="RealityDiff AI application demo"></a><br>**[RealityDiff AI](https://github.com/IkhlasQass19/RealityDiff-AI)** · [More views](https://github.com/IkhlasQass19/RealityDiff-AI/blob/main/docs/screenshots.md) |
| <a href="https://github.com/IkhlasQass19/UrbanPulse-AI"><img src="pics/demos/UrbanPulse-AI.png" width="420" alt="UrbanPulse AI application demo"></a><br>**[UrbanPulse AI](https://github.com/IkhlasQass19/UrbanPulse-AI)** · [More views](https://github.com/IkhlasQass19/UrbanPulse-AI/blob/main/docs/screenshots.md) | <a href="https://github.com/IkhlasQass19/ModelGuardian"><img src="pics/demos/ModelGuardian.png" width="420" alt="ModelGuardian application demo"></a><br>**[ModelGuardian](https://github.com/IkhlasQass19/ModelGuardian)** · [More views](https://github.com/IkhlasQass19/ModelGuardian/blob/main/docs/screenshots.md) |
| <a href="https://github.com/IkhlasQass19/DriftSense-AI"><img src="pics/demos/DriftSense-AI.png" width="420" alt="DriftSense AI application demo"></a><br>**[DriftSense AI](https://github.com/IkhlasQass19/DriftSense-AI)** · [More views](https://github.com/IkhlasQass19/DriftSense-AI/blob/main/docs/screenshots.md) | <a href="https://github.com/IkhlasQass19/Biochem-atlas"><img src="pics/demos/Biochem-atlas.png" width="420" alt="BioChem Atlas AI application demo"></a><br>**[BioChem Atlas AI](https://github.com/IkhlasQass19/Biochem-atlas)** · [More views](https://github.com/IkhlasQass19/Biochem-atlas/blob/main/docs/screenshots.md) |

## Education and languages

I earned a master’s in **Software Engineering** (2022–2024) and a bachelor’s in **Mathematics and Computer Science** (2019–2022) at Université Mohammed Premier. I speak Arabic (native), English (fluent) and French (proficient).
