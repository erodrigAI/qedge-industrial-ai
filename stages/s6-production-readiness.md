# S6 · Production readiness

[← Back to overview](../README.md) · Release `v06`

**From "it works on my PC" to something another engineer can run, test and understand: validation in two layers (on the PC with the real models, then CI on every push), the API in a container, one end-to-end test across every link with a person deciding, and architecture documented as C4 + ADRs.**

| End-to-end test | Validation | Cost |
|---|---|---|
| **9/9 links** passed in both runs (API in Docker and native) | On the PC: **224 tests, none skipped** + a checklist per stage · CI on every push, **~2 min**, no secrets | **US$ 0.0039** for both runs, model calls included |

> **How it runs today:** the end-to-end test is a backend command-line tool. It stops before the decision: a person approves or rejects with the same command-line tools as in S5, and the test then checks what happened. No front end or UI for this yet.

---

## 1. Goal

Make the system something that can be trusted and handed over: every change tested automatically, the API runnable in a container, the whole chain (photo → inspection → MQTT → database → agents → human decision → report) proven in one test, and the architecture written down so another engineer can follow it.

## 2. Challenges

- **The real validation needs what git doesn't have**: models, images, the GPU and the broker stay on the PC, so the full checks run there, and CI can only cover the rest and must say what it skipped.
- **No secrets in CI**, and no test may call the model, tracing, the real broker or the real database.
- **A container that doesn't slow the plant**: the laptop's GPU is not available inside Docker.
- **One test across all the links**, without the test ever approving an action on its own.
- **Docs that stay readable** on GitHub, not diagrams that only render on one machine.

## 3. Architecture

<p align="center"><img src="../docs/diagrams/s6_production_readiness.svg" width="100%" alt="S6: end-to-end test chain from test lot to report, with CI, Docker and C4 docs around it"></p>

**One test lot crosses every link built in S1–S5, and a person still makes the decision.** Around it: validation on the PC at each stage plus CI on every push, the API also packaged as a container, and the architecture documented in C4 levels with decision records.

<details>
<summary><b>Design decisions</b></summary>

| Decision | Why |
|---|---|
| Two validation layers: assisted validation on the PC first, CI as a safety net | The PC has the real models, images, GPU and broker; CI catches regressions on every push |
| CI with pytest on Linux on every push and pull request, no secrets, read-only permissions | Nothing sensitive leaves the PC |
| Tests that need models, data, GPU or broker are skipped in CI with a stated reason | Honest CI: 8 skipped and listed, all of them pass on the PC |
| API in Docker as an **optional** profile; the native API stays the main option | Native uses the laptop GPU and the webcam; Docker is for portability |
| Image without models, data or keys; models mounted read-only at run time; non-root user | Nothing private baked into the image |
| The end-to-end test stops before the decision and never calls approve or reject (covered by a test) | The human decision stays human, even in a test |
| C4 diagrams as simple Mermaid flowcharts + one sequence diagram; ADRs one page each | They render on GitHub; decisions are traceable with their numbers |
| API contract and MQTT topics unchanged (only a Dockerfile added) | Readiness work must not break S1–S5 |
</details>

## 4. What I built

### The key finding: Docker has a real cost on this hardware

The container works end to end, but **warm inference is ~2.2× slower than native (1252 vs 577 ms per photo)**. Inside Docker there is no access to the laptop's integrated GPU, so PatchCore falls back to CPU. That is why **the native API stays the main option and Docker is an optional profile**, used for portability, not for the line.

| `/predict` time | Docker (CPU + CPU) | Native (YOLO CPU + PatchCore GPU) |
|---|---|---|
| One photo, warm | 1252 ms | 577 ms |
| Mean of the 12 end-to-end photos | 2120 ms | 857 ms |
| 12 requests, wall clock | 78.4 s | 11.9 s |

Inference explains only about 25 of the 78 s in Docker; the rest happens outside inference and its cause is **not identified yet** (in the backlog).

<details>
<summary><b>Step 1 · Validation in two layers</b></summary>

**Layer 1 · Assisted validation on the PC, at each stage (the main one).** During integration, in VS Code and with a coding agent, every stage closes with a verification checklist (what was run, the result, the numbers), against the real models, images, GPU and broker. **224 tests pass there, none skipped**, plus real runs such as the end-to-end test in Step 3. The results on every stage page come from these checklists.

**Layer 2 · CI on GitHub, an automatic safety net on every push.** It runs everything that doesn't need models, data, GPU or broker:

<p align="center"><img src="../images/s6/ci_green.png" width="640" alt="Green CI run on GitHub Actions: tests job passed in 2 min 6 s"></p>

<sub>A green run on push: the tests job took 2 min 6 s. The production repository is private.</sub>

- GitHub Actions on Ubuntu with Python 3.11, pip cache, then `pytest`; read-only permissions, no secrets, tracing off. About **126 s** per run; it passed on the first attempt on Linux.
- **8 tests skipped in CI**, each with its reason (models, data, GPU or broker are not in git). They run in layer 1.
- No test calls the model, Langfuse, a real MQTT broker or the real database.
</details>

<details>
<summary><b>Step 2 · The API in Docker</b></summary>

- Slim Python image with the API only, non-root user. **No models, data or keys inside** (checked by listing the image: empty model and data folders, no environment file).
- Started with a Compose profile; without the profile the stack is the same as before (PostgreSQL + n8n), so S3–S5 are untouched.
- Healthy in about a minute (model loading 28 s). It reports the GPU fallback as a warning: PatchCore runs on CPU.
- A 3-photo test lot reached the database through MQTT and n8n: 3 rows, no duplicates.
- Image size 3.79 GB on disk. Lesson learned: the build fails when the disk is nearly full; keep ~10 GB free.
- **Known limit (from reading the code, not tested live):** replacing the reference manual through the containerized API would not reindex it, because the indexing tool is not in the image. Reindexing is done on the PC.
</details>

<details>
<summary><b>Step 3 · End-to-end test with a human decision</b></summary>

Two runs with 12 test photos each (from my own second photo set, not production parts), one with the API in Docker and one native. Both passed all 9 links:

| Link | Docker run | Native run |
|---|---|---|
| API | ok | ok |
| `/predict` | 12/12 · 2 OK · 10 NOK | 12/12 · 2 OK · 10 NOK |
| MQTT results | 12/12 on the broker | 12/12 on the broker |
| n8n → PostgreSQL | 12/12 rows · 0 duplicated | 12/12 rows · 0 duplicated |
| Proposal | block the lot · 83.3 % NOK · checks ok | block the lot · 83.3 % NOK · checks ok |
| Review | agrees | agrees |
| Human decision | **approved** | **rejected** |
| MQTT actions | published | not published (correct) |
| Report | Markdown + PDF + database row | Markdown + PDF + database row |

The decisions were mine: I wrote the approve and reject commands and the coding agent ran them as written. **Both were test decisions.** The test tool itself never approves or rejects. Model cost: US$ 0.0022 (Docker run) + US$ 0.0017 (native run) = **US$ 0.0039**.
</details>

<details>
<summary><b>Step 4 · Architecture as C4 + ADRs</b></summary>

<img src="../docs/diagrams/s6_c4_containers.svg" width="100%" alt="C4 container diagram: QEdge, inspection API, node store, MQTT broker, n8n and PostgreSQL in Docker, agent console, and external model API, BigQuery and Langfuse">

- **C4**: context, containers, components of the API and of the agents/console, plus the S5 sequence (photo → … → actions topic). Each level has a table: element, what it does, technology, where it runs.
- The C4-specific Mermaid diagrams overlapped labels and crossed arrows, so they became simple flowcharts with groups; GitHub's renderer still refused some, and a simplified syntax fixed it.
- **6 ADRs**, accepted, one page each (context · decision · discarded alternatives · consequences), with the numbers behind each decision:

| ADR | Decision | Date |
|---|---|---|
| 0001 | YOLO + PatchCore with one recipe per product; OpenVINO with fallback | 2026-12-03 |
| 0002 | MQTT with a store-and-forward outbox in SQLite | 2026-12-03 |
| 0003 | n8n + PostgreSQL listening to MQTT, without changing the API | 2026-12-09 |
| 0004 | RAG with Claude Haiku and local embeddings in pgvector | 2026-12-11 |
| 0005 | Human approval with two agents and a single reference manual | 2026-12-12 |
| 0006 | Optional Docker for the API; CI on Linux with pytest only | 2026-12-13 |
</details>

## 5. Outcome

- ✅ Validation in two layers: a checklist and 224 tests on the PC at each stage, and CI on every push without secrets.
- ✅ The API also runs in a container, without models, data or keys inside.
- ✅ One end-to-end test proves every link from photo to report, with a person deciding.
- ✅ Architecture documented as C4 levels and decision records.
- ⏭️ Backlog: linter in CI, image in a registry, scheduled end-to-end run, and the cause of the extra time in Docker.

**Next stage → S7 · Edge:** the Jetson Orin Nano at a real inspection station.

<sub>Stack: GitHub Actions · pytest · Docker Compose · OpenVINO · MQTT · n8n · PostgreSQL · Claude Haiku · Mermaid (C4) · ADRs</sub>
