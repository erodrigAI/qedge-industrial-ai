# Industrial AI Operations Copilot · QEdge

**Automated visual inspection for industrial parts, built stage by stage from the model to the plant.**

YOLO finds each screw, PatchCore judges it OK / NOK, and the result flows from an edge node through MQTT and an LTE IoT gateway to the cloud, with a desktop app for the operator.

> Showcase repository: goals, architecture, results and the notebooks behind them. Production source code is private.


```mermaid
flowchart LR
  CAM["Camera"] --> V["Vision<br/>YOLO + PatchCore"]
  V --> N["Edge node<br/>API + local storage"]
  N --> HMI["Operator app<br/>QEdge"]
  N --> MQ["MQTT"]
  MQ --> GW["IoT gateway<br/>LTE"]
  GW --> CL["Cloud<br/>Pub/Sub + BigQuery"]
  N --> AU["Automation + RAG<br/>n8n"]
```
<p align="center">
  <img src="docs/diagrams/qedge_hero.svg" width="100%" alt="QEdge: Inspect, Decide, Connect, Report">
</p>

<details>
<summary><b>Technical view</b></summary>

```mermaid
flowchart LR
  CAM["Camera"] --> V["Vision<br/>YOLO + PatchCore"]
  V --> N["Edge node<br/>API + local storage"]
  N --> HMI["Operator app<br/>QEdge"]
  N --> MQ["MQTT"]
  MQ --> GW["IoT gateway<br/>LTE"]
  GW --> CL["Cloud<br/>Pub/Sub + BigQuery"]
  N --> AU["Automation + RAG<br/>n8n"]
```

</details>

## Stages

Each stage has its own page with the same structure: goal → challenges → architecture → what was built.

| # | Stage | What it adds | Key result | Status |
|---|---|---|---|---|
| S1 | [Vision](stages/s1-vision.md) | Two-stage inspection: YOLO26n detects, PatchCore judges | mAP50 1.0 · AUROC 0.905 on own parts | ✅ v01 |
| S2 | Integration | Inspection API, desktop app, MQTT, IoT gateway, OpenVINO | | 🔜 |
| S3 | Automation + RAG | n8n orchestration, PostgreSQL, analytics, document Q&A | | 🔜 |
| S4 | LLMOps | Tracing and evaluation of the LLM parts | | 🔜 |
| S5 | Agents | Operations agent calling the inspection system | | 🔜 |
| S6 | Cloud | Inspection results to BigQuery, NOK images to storage | | ⏳ |
| S7 | Edge | Jetson Orin Nano, real inspection station | | ⏳ |

Each release (`v01`, `v02`, …) is a snapshot of the repository at the end of a stage.

## Repository

```
├── README.md        ← this page
├── stages/          ← one page per stage
├── docs/diagrams/   ← architecture diagrams
├── notebooks/       ← executed notebooks, grouped by stage
├── results/         ← figures and metric tables, by stage
└── media/           ← screenshots, GIFs, videos
```

## About

Automation engineer moving into industrial AI: computer vision at the edge, IIoT and LLM-based operations tooling.
<!-- PLACEHOLDER: LinkedIn / email -->



![Uploading qedge_hero.svg…]()
