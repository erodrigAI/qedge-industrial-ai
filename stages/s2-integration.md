# S2 · Integration

[← Back to overview](../README.md) · Release `v02`

**Turn the two models into a system a line could run: an inspection node that decides, stores and reports, an operator app, and an IoT gateway, all on a laptop without an NVIDIA GPU.**

| Speed (OpenVINO on Intel iGPU) | Reliability | Live inspection |
|---|---|---|
| **~1.3 s** per photo (was 3.5–5.3 s) · PatchCore **3.8×** faster | Inspects offline, **no lost results** when the network drops | Trigger to OK/NOK in **1.1–1.5 s** |

---

## 1. Goal

Take YOLO + PatchCore out of the notebooks and build what a plant actually needs around them: a service that inspects and decides, keeps every result even without network, reports each part as a small event, lets an operator inspect, watch live and review history, and monitors and configures the devices on the line.

## 2. Challenges

- **No NVIDIA GPU**: PatchCore alone took ~0.7–0.9 s per screw on the CPU; a photo with 5 screws, ~5 s.
- **The network is not reliable**: the line cannot stop because a broker, a PC or the cloud is down.
- **Cellular data is limited**: the IoT gateway goes out over LTE, so every byte counts.
- **Same model, different numbers**: exporting a model can silently change its scores.
- **Device health**: know at a glance if a node or gateway is online, late or down.

## 3. Architecture

<p align="center"><img src="../docs/diagrams/s2_system.svg" width="100%" alt="S2 system: inspection node, MQTT broker, QEdge app, IoT gateway, cloud"></p>

The **inspection node is autonomous**: it is the only part that touches the models, and it saves every result locally before publishing it. The desktop app and the cloud are observers, never in the critical path. If the app closes, the node keeps inspecting.

<details>
<summary><b>Store-and-forward</b></summary>

<p align="center"><img src="../docs/diagrams/s2_store_forward.svg" width="100%" alt="Store-and-forward flow"></p>

Each part is stored as *pending*, published with MQTT QoS 1, and marked *sent* when the broker acknowledges it. If the broker is down, inspection continues and pending parts are sent in order, without duplicates, when it comes back. Tested by stopping the broker by hand.
</details>

<details>
<summary><b>Design decisions</b></summary>

| Decision | Why |
|---|---|
| The node is the only one that touches the models | Swap PC for Jetson without touching the app |
| Save first, publish later (outbox) | The line never depends on the network |
| Remote config as retained MQTT messages | Device applies it on reconnect and confirms it in its heartbeat |
| Inference backend per product recipe, with fallback (iGPU → CPU → PyTorch) | Same code on laptop, CPU-only PC or Jetson |
| Only small JSON over LTE, images stay on the node | ~24 MB/month at 2,000 parts/day |
</details>

## 4. What I built

### The key finding: measure by hand to catch silent bugs

Moving the models to OpenVINO made inspection about **4× faster**, but measuring each step by hand showed two bugs that changed results without any error:

| Bug | Cause | Fix |
|---|---|---|
| PatchCore scores differed up to **0.165** between training and the API | The exported model resized images without antialiasing; training used it | One fixed resize outside the model |
| YOLO on OpenVINO **missed a screw** (confidence 0.195 vs 0.261) | The static export padded the photo to a square; YOLO26's attention reacts to that padding | Dynamic-shape export: same result as PyTorch, and faster |

| Stage | PyTorch | OpenVINO |
|---|---|---|
| PatchCore per screw | 664 ms | **173 ms** (iGPU) |
| Full photo, 4–5 screws | 3.5–5.3 s | **~1.3 s** |
| YOLO per photo | 334 ms | **143 ms** (dynamic, 5/5 screws) |

<!-- PLACEHOLDER: GIF or screenshot of the Live Inspection screen -->
![QEdge live inspection](../images/s2/qedge_live.png)

<details>
<summary><b>Step 1 · Inspection API</b></summary>

FastAPI service with product recipes (models, thresholds, backend), automatic or manual lot, sessions, and per-part results with annotated image. A part is OK if every screw is OK, NOK if any fails, EMPTY if no screw is found. Fail-safe: if inference fails, the part is NOK with an error.

Main endpoints: health, products, predict, sessions and pieces, live stream, trigger, live stats. 73 automated tests.
</details>

<details>
<summary><b>Step 2 · QEdge desktop app</b></summary>

Native window (NiceGUI), Spanish / English. Talks to the node over HTTP and listens to MQTT.

| Screen | What it does |
|---|---|
| Data Explorer | Inspect photos from disk: boxes, scores, OK/NOK |
| Live Inspection | Video with overlays, manual trigger or automatic mode, counters |
| Sessions | History per node, delivery state per part (pending / sent / error) |
| Device Manager | Nodes and gateways, broker panel, remote config, alarm bell (green / yellow / red) |

<!-- PLACEHOLDER -->
| Data Explorer | Device Manager |
|---|---|
| ![explorer](../images/s2/qedge_explorer.png) | ![devices](../images/s2/qedge_devices.png) |
</details>

<details>
<summary><b>Step 3 · MQTT, device health and remote config</b></summary>

| Topic (under a plant/line prefix) | Retained | Content |
|---|---|---|
| `inspection` | no | Part result without image (~309 B) |
| `nodes/<id>/state` | yes, Last Will = offline | Heartbeat: product, lot, model, intervals, pending outbox |
| `nodes/<id>/config` | yes | Heartbeat interval, publish mode (immediate / batch) |
| `gateways/<id>/state` · `/config` | yes | Gateway heartbeat and its config |
| `sensors/<id>/<sensor>` | no | Sensor readings |

Measured by hand: Last Will fires in **0.5 s** if the process dies, **8.4 s** if the cable is cut (keepalive 5 s). The gateway has no Last Will, so it is marked down after 3 missed heartbeats.
</details>

<details>
<summary><b>Step 4 · IoT gateway and cloud telemetry</b></summary>

A MikroTik KNOT (RouterOS 7) acts as the machine's IoT gateway: LAN router, BLE temperature and humidity sensors, LTE uplink and MQTT client. Its heartbeat interval and sensor period are set from QEdge with retained messages, applied by an on-device script.

Over LTE Cat-M and TLS, it also publishes to a broker on a small Google Cloud VM; a bridge forwards each message to Pub/Sub, which writes it as a row in BigQuery. A budget alert caps the cost (~USD 6/month). Inspection results go to the cloud in a later stage.
</details>

<details>
<summary><b>Problems solved along the way</b></summary>

| Symptom | Cause | Fix |
|---|---|---|
| Live view marked good screws NOK | Camera opened at 640×480, model trained at 1920×1080 | Capture at 1920×1080 (next stage) |
| iGPU took ~20 s to start | OpenVINO compiles the model at load | OpenVINO model cache |
| Gateway can't send a Last Will | RouterOS MQTT client limitation | Timeout after 3 missed heartbeats |
| Cloud VM proposed a 500 GB disk | Console default | Standard 30 GB disk |
</details>

<details>
<summary><b>Hands-on notebooks</b></summary>

Each tool was also used by hand, outside the application, to understand and verify it.

| Notebook | What it shows |
|---|---|
| [`man_02_openvino_eng`](../notebooks/man_02_openvino_eng_git.ipynb) | Export to OpenVINO, inspect the graph, benchmark CPU vs iGPU, find the resize bug |
| [`man_03_mqtt_eng`](../notebooks/man_03_mqtt_eng_git.ipynb) | Retained messages, QoS, Last Will timing, LTE data cost |
| [`man_04_yolo_openvino_eng`](../notebooks/man_04_yolo_openvino_eng_git.ipynb) | Root cause of the missed screw and comparison of fixes |
</details>

## 5. Outcome

- ✅ Inspection node with API, local storage, store-and-forward and live inspection.
- ✅ Desktop app to inspect, watch live, review history and manage devices.
- ✅ IoT gateway integrated over MQTT, with telemetry reaching BigQuery over LTE.
- ✅ ~4× faster on the same laptop, with two silent export bugs found and fixed.
- ⏭️ Next: camera at full resolution, retrain PatchCore with a second photo round.

**Next stage → S3 · Automation + RAG:** n8n orchestration, PostgreSQL, analytics and Q&A over technical documents.

<sub>Stack: FastAPI · OpenVINO · NiceGUI · SQLite · MQTT (Mosquitto, paho) · MikroTik RouterOS 7 · GCP Pub/Sub · BigQuery</sub>
