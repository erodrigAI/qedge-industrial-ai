<h1 align="center"><b>QEdge · Industrial AI Operations</b></h1>

<p align="center">
  <img src="docs/diagrams/qedge_hero.svg" width="100%" alt="QEdge: Inspect, Decide, Connect, Report">
</p>

YOLO finds each screw, PatchCore judges it OK / NOK, and the result flows from an edge node through MQTT and an LTE IoT gateway to the cloud, with a desktop app for the operator. Built stage by stage, from the model to the plant.

> Showcase repository: goals, architecture, results and the notebooks behind them. Production source code is private.

### Architecture

<p align="center"><img src="docs/diagrams/qedge_architecture.svg" width="100%" alt="QEdge architecture"></p>

## Stages

Each stage has its own page with the same structure: goal → challenges → architecture → what was built.

| # | Stage | What it adds | Key result | Status |
|---|---|---|---|---|
| S1 | [Vision](stages/s1-vision.md) | Two-stage inspection: YOLO26n detects, PatchCore judges | mAP50 1.0 · AUROC 0.905 on own parts | ✅ v01 |
| S2 | [Integration](stages/s2-integration.md) | Inspection API, desktop app, MQTT, IoT gateway, OpenVINO | ~1.3 s per photo on a laptop · no lost results offline | ✅ v02 |
| S3 | [Analytics](stages/s3-analytics.md) | n8n + PostgreSQL: every part and heartbeat stored, hourly summary, % NOK alert | 177 = 177 parts · outage losses recovered by reconciliation | ✅ v03 |
| S4 | [RAG + agent](stages/s4-rag-agent.md) | Document Q&A with citations, LangGraph agent, inspection reports, Langfuse tracing | 20/20 on the Q&A evaluation · report per lot | ✅ v04 |
| S5 | [Human approval](stages/s5-human-approval.md) | Two agents propose and review actions; a person approves | bad proposals stopped 3/3 in every run · ≈ US$ 0.0007 per action | ✅ v05 |
| S6 | [Production readiness](stages/s6-production-readiness.md) | CI, API in Docker, end-to-end test with a human decision, C4 and ADRs | 9/9 links end to end · 224 tests on the PC + CI on every push | ✅ v06 |
| S7 | Edge | Jetson Orin Nano, real inspection station | | ⏳ |

Each release (`v01`, `v02`, …) is a snapshot of the repository at the end of a stage.

## Repository

```
├── README.md        ← this page
├── stages/          ← one page per stage
├── docs/diagrams/   ← architecture diagrams
├── images/          ← screenshots and result figures, by stage
└── notebooks/       ← executed notebooks
```

## About

Engineering and technology professional with over a decade of experience in intelligent systems and industrial automation, combining AI engineering, industrial systems architecture, OT/IT integration, and digital transformation.
Focused on designing and implementing AI-driven solutions that connect industrial operations, technology, and business objectives.
<!-- PLACEHOLDER: LinkedIn / email -->
