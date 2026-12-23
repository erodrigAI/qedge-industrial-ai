# S3 · Analytics

[← Back to overview](../README.md) · Release `v03`

**Turn inspection events into plant data: every part and heartbeat lands in a database, with hourly summaries and a % NOK alert, without touching the inspection node.**

| Completeness | Resilience | Consistency |
|---|---|---|
| **177 = 177** parts in the node and in PostgreSQL after 15 min of replay | 3 n8n outages lost **12 of 15** parts; reconciliation **recovered all 12** | % NOK per lot in the database = the operator app (**85.3 %**) |

---

## 1. Goal

Give the plant a single place to ask "how much did we produce, how much was NOK, which devices were down?". The data must arrive complete and without duplicates, survive restarts, and the inspection node must not change: the plant layer only listens to what the node already publishes.

## 2. Challenges

- **No lost or duplicated parts** when n8n or the database restarts, and proof that it holds.
- **Zero changes to the node**: integration has to happen around it, not inside it.
- **One PC runs everything**: node, broker, app, n8n and the database.
- **Security**: n8n and the database must not be reachable from outside the PC.
- **Trust the numbers**: the analytics must match what the operator already sees.

## 3. Architecture

<p align="center"><img src="../docs/diagrams/s3_analytics.svg" width="100%" alt="S3: node, MQTT, n8n, PostgreSQL, checked against QEdge"></p>

**n8n listens; the node doesn't know it exists.** It subscribes to the broker with a persistent session and QoS 1, and each part is inserted once, keyed by node, timestamp and piece id. Because the node keeps every part in its own database, a **reconciliation step** compares node and PostgreSQL and republishes anything missing.

<details>
<summary><b>Design decisions</b></summary>

| Decision | Why |
|---|---|
| n8n subscribes with a persistent session, fixed client id and QoS 1 | The broker queues messages while n8n is down (necessary, but not enough: see below) |
| Reconciliation against the node's own database | The node is the source of truth; anything missing downstream can be republished |
| Unique key (node, timestamp, piece id), duplicates ignored | A message delivered twice becomes one row |
| The node's API and topics don't change | The plant layer can be added or removed without touching inspection |
| PostgreSQL and n8n in Docker, bound to localhost only | Nothing exposed outside the PC |
| Summaries and % NOK in SQL views | Logic versioned with the code, no extra dashboard service |
</details>

## 4. What I built

### The key finding: a correct configuration still lost data

The textbook setup for "no lost messages" is a persistent session, a fixed client id and QoS 1. A first outage test passed (60/60), so it looked solved. When I repeated it with real parts, **three controlled n8n outages lost 5, 5 and 2 of 5 parts**.

The cause is a race at reconnect: the broker delivers the queued messages as soon as the client connects, and any message that arrives before the workflow's handler is registered is acknowledged and dropped. I reproduced it with a test client: handler registered before connecting, 5/5; registered 50 ms after, **0/5**.

The fix doesn't depend on n8n: the node already keeps every part in its own database, so a **reconciliation script**, now scheduled every hour, compares node and PostgreSQL and republishes the missing parts with their original timestamp. After each of the three outages it recovered all of them, and node = database. **Lesson: don't trust delivery guarantees across a component you don't control; reconcile against the source of truth.**

<details>
<summary><b>Step 1 · Plant platform: PostgreSQL + n8n in Docker</b></summary>

Docker Compose with PostgreSQL and n8n on the same PC, ports bound to localhost, secrets in an env file outside git, documented backup and restore. A dedicated schema with tables for parts, heartbeats, hourly summaries and alerts, plus views for NOK per hour and per lot. It loads automatically on a fresh volume.
</details>

<details>
<summary><b>Step 2 · Workflows</b></summary>

| Workflow | What it does |
|---|---|
| W1 · Parts | Part events (immediate and batch mode) → parts table, no duplicates |
| W2 · Heartbeats | Device heartbeats → heartbeats table |
| W3 · Summary | Every hour: summary row, and an alert if % NOK goes above a threshold with a minimum number of parts |

Workflows are exported to the repository, without credentials.

| W1 · Parts | W3 · Hourly summary |
|---|---|
| ![W1 parts workflow](../images/s3/n8n_w1_parts.png) | ![W3 summary workflow](../images/s3/n8n_w3_summary.png) |
</details>

<details>
<summary><b>Step 3 · Verification</b></summary>

| Test | Result |
|---|---|
| 15 min of replay, count parts in node vs database | 177 = 177 |
| 3 controlled n8n outages, 5 real parts each | lost 5, 5 and 2 (12 of 15) |
| Reconciliation after each outage | 12 of 12 recovered, node = database |
| Reconciliation applied twice (automated test) | no duplicates |
| % NOK per lot, database vs operator app | equal (85.3 %) |
| Hourly summary with test data (W3) | 20 parts, 8 NOK → alert at 40 % vs 20 % threshold |

A small check tool compares node and database for any time window, and a notebook queries the tables and views.
</details>

<details>
<summary><b>Hands-on notebook</b></summary>

[`man_05_n8n_aiops_eng`](../notebooks/man_05_n8n_aiops_eng_git.ipynb) is a test bench for the three workflows, run by hand against the live stack: it publishes parts and heartbeats, then checks what landed in PostgreSQL.

| Check | Result |
|---|---|
| One OK and one NOK part → parts table (W1) | ✅ |
| Same part sent twice → one row (W1) | ✅ |
| Node heartbeat → heartbeats table (W2) | ✅ |
| Hourly summary and alert (W3), test data | ✅ 20 parts, 8 NOK → alert at 40 % (threshold 20 %) |
The outage part of this notebook led to the reconciliation finding above.
</details>

<details>
<summary><b>Step 4 · Live camera at full resolution, and an open limitation</b></summary>

| Good screw · OK · 0.39 | Good screw · OK · 0.45 | Rusty screw · NOK · 0.84 |
|---|---|---|
| ![ok 1](../images/s3/qedge_live_ok.png) | ![ok 2](../images/s3/qedge_live_ok_2.png) | ![nok](../images/s2/qedge_live.png) |

The live view runs at 1920×1080, the same resolution as training. Threshold 0.5: good screws score below it, the rusty one well above.

**Open limitation: lighting (domain shift).** False NOKs still happen live: the bench lighting does not match the conditions of the training photos and cannot be improved much at home. Planned fix: retrain PatchCore on photos taken with the live camera, in the light of the real station.
</details>

## 5. Outcome

- ✅ Parts and heartbeats in PostgreSQL without duplicates; missing parts found and restored by reconciliation.
- ✅ Outage losses found (12 of 15), root cause reproduced, and recovered by reconciliation.
- ✅ Reconciliation scheduled every hour; first scheduled run: 677 = 677 parts, nothing missing.
- ⏭️ Let the % NOK alert re-check parts that arrive late.
- ✅ Hourly summary and % NOK alert, consistent with the operator app.
- ✅ Inspection node unchanged.
- ⚠️ Live false NOKs from lighting mismatch: retrain on live-camera photos (planned).

**Next stage → S4 · RAG + agent:** questions over the documentation with citations, a LangGraph agent over the plant data, and automatic inspection reports.

<sub>Stack: n8n · PostgreSQL · Docker Compose · MQTT · SQL views</sub>
