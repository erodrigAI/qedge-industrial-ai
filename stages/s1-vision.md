# S1 · Vision

[← Back to overview](../README.md) · Release `v01`

**Find every screw in a photo and decide OK / NOK for each one, without a large set of labelled defects.**

| Detection (YOLO26n) | Anomaly detection (PatchCore) |
|---|---|
| mAP50 **1.0** · recall **1.0** | AUROC **0.905** on own parts · **0.966** on MVTec AD benchmark |

---

## 1. Goal

An inspection an industrial line could actually use: it finds screws in any position, flags rust, damaged threads or scratches, learns from good parts only (defects are rare and keep changing), runs on modest hardware (laptop today, Jetson later) and every result is reproducible.

## 2. Challenges

- **Few defects** to train a supervised classifier.
- **Thin, rotated screws**: loose boxes, crops with background and neighbours.
- **Small dataset**: 82 webcam photos.
- **No local GPU**: train in the cloud, keep inference light.
- **Domain gap** between a clean benchmark and real parts.

## 3. Architecture

<p align="center"><img src="../docs/diagrams/s1_pipeline.svg" width="100%" alt="Two-stage inspection: YOLO26n then PatchCore"></p>

Two simple jobs instead of one hard one. YOLO needs only boxes (cheap to label). PatchCore learns "normal" from good parts, so it catches defect types it has never seen and shows where the anomaly is.

<details>
<summary><b>How PatchCore works</b></summary>

<p align="center"><img src="../docs/diagrams/s1_patchcore.svg" width="100%" alt="How PatchCore works in four steps"></p>

No backpropagation: training fills a memory bank of features from `wide_resnet50_2` (layer2 + layer3).
</details>

<details>
<summary><b>Development setup</b></summary>

<p align="center"><img src="../docs/diagrams/s1_dev_setup.svg" width="100%" alt="Development setup"></p>

- One labelling pass gives two datasets: boxes for YOLO, `good/` and `defect/` crops for PatchCore.
- Split **by source photo**, so the same light and background never land in train and test.
- MLflow logs parameters, metrics, latency and model of every run.
</details>

## 4. What I built

### The key finding: look at the errors before collecting more data

PatchCore on my own crops first gave **AUROC 0.843**. The error review showed crops were *stretched* to 256x256, so each screw was deformed differently depending on length and angle, and "normal" stopped being consistent. Centering each crop in a padded square, with no new data and no model change, raised it to **0.905**.

| A · Stretched (0.843) | B · Square, padded (0.905) |
|---|---|
| ![stretched](../images/s1/03_errors_stretched.png) | ![square](../images/s1/03b_errors_square.png) |

<details>
<summary><b>Step 1 · Benchmark: PatchCore on MVTec AD screw</b></summary>

A public reference before touching my own data.

| Image AUROC | Image F1 | Pixel AUROC |
|---|---|---|
| 0.966 | 0.955 | 0.989 |

| Good | Thread defect | Scratch on neck | Manipulated front |
|---|---|---|---|
| ![good](../images/s1/002_good.png) | ![thread](../images/s1/004_thread.png) | ![neck](../images/s1/001_neck.png) | ![front](../images/s1/003_front.png) |

</details>

<details>
<summary><b>Step 2 · Own dataset</b></summary>

| Photos | Labelled | YOLO split | PatchCore crops |
|---|---|---|---|
| 82, 1920x1080, 1-6 screws each | 64 in Label Studio | 51 train / 13 val | 103 good / 60 defect |

![label studio](../images/s1/LabelStudio_defect.png)
</details>

<details>
<summary><b>Step 3 · Detection: YOLO26n</b></summary>

1024 px input (thin screws in a 1920x1080 frame), early stopping.

| Precision | Recall | mAP50 | mAP50-95 | Inference (T4) |
|---|---|---|---|---|
| 0.971 | 1.0 | 1.0 | 0.651 | 6.2 ms |

Finds every screw. mAP50-95 is lower because straight boxes fit diagonal screws loosely. Validation is small and from the same session, so optimistic. The confidence on each box means "is a screw", not "is good".

![yolo](../images/s1/val_batch0_pred.jpg)

</details>

<details>
<summary><b>Step 4 · Anomaly detection on own screws: full comparison</b></summary>

| | Stretched | Square, padded |
|---|---|---|
| Image AUROC | 0.843 | 0.905 |
| Image F1 | 0.887 | 0.908 |
| Lowest-scored defects (escapes) | 0.42 – 0.52 | 0.52 – 0.55 |
| Highest-scored good parts (false alarms) | 0.62 – 0.66, crossing screws | up to ~0.65, very long screws, neighbours |

What remains is a **capture** problem, turned into a protocol: fixed camera and light, plain background, 1-2 horizontal screws per photo, part id in the file name.

Hands-on notebook: [`man_01_patchcore_eng_git`](../notebooks/man_01_patchcore_eng_git.ipynb) rebuilds the PatchCore score by hand (features → memory bank → nearest neighbour) on the production model and matches Anomalib exactly.
</details>

<details>
<summary><b>Problems solved along the way</b></summary>

| Symptom | Cause | Fix |
|---|---|---|
| Training stuck at 0/10 | Reading data from Drive | Copy to Colab local disk |
| `RecursionError` in progress bar | Rich bar in Colab | TQDM progress bar |
| MLflow "maintenance mode" | MLflow 3.x file backend | Allow file store |
| Label Studio `$undefined$` | Photos imported before template | Template first, re-import |
| YOLO learning "no screws" | Unlabelled photos in split | Skip photos without boxes |
</details>

## 5. Outcome

- ✅ Two models on own data, logged in MLflow, plus a benchmark reference.
- ✅ Error analysis turned into a fix (+0.06 AUROC) and a capture protocol.
- ⏭️ Next: new photo round with the protocol, capture with the Jetson camera.

**Next stage → S2 · Integration:** the models leave the notebooks and become a running system (API, desktop app, MQTT, OpenVINO).

<sub>Stack: Python · PyTorch · Anomalib 2.8 · Ultralytics YOLO26 · MLflow · Label Studio · Colab</sub>
