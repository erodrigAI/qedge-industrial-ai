# S4 · RAG + agent

[← Back to overview](../README.md) · Release `v04`

**Ask the plant in plain language: answers from the documentation with citations, from the inspection data with real numbers, and an inspection report per lot, all read-only and traced.**

| Document Q&A | Agent | Report |
|---|---|---|
| **20/20** on a 20-question evaluation, with citations · US$ 0.0099 for all 20 | 3 read-only tools: documents, inspection data, device status | Per lot, Markdown + PDF, Spanish or English · ~US$ 0.001 each |

> **How it runs today:** from backend command-line tools, with no front end or UI yet. Questions are free text, but the answers follow fixed rules: documentation answers come only from the indexed documents, numbers come from fixed SQL queries through a read-only database user, and the model never writes SQL. QEdge screens for this are in the backlog.

---

## 1. Goal

Let a supervisor ask "what does the procedure say about this defect?", "how much was NOK in lot X?" or "which devices were down?" and get a correct answer with its source, and get an inspection report per lot without writing it by hand. The AI can read and explain, but never change data or control the machine.

## 2. Challenges

- **No invented answers**: if it is not in the documentation, say so.
- **Numbers must be real**: figures come from SQL, not from the language model.
- **Read-only by design**: the agent must not be able to modify anything.
- **Cost and observability**: know what each answer cost and why it said what it said.
- **Measure quality**, not just demo it.

## 3. Architecture

<p align="center"><img src="../docs/diagrams/s4_rag_agent.svg" width="100%" alt="S4: LangGraph agent with three read-only tools, inspection report and Langfuse tracing"></p>

**The language model writes, the tools decide the facts.** The agent chooses between three read-only tools; documents come from a RAG index with citations, numbers from fixed SQL queries with a read-only database user, device status from heartbeats. The report uses the same sources and one model call for the diagnosis and recommendations.

<details>
<summary><b>Design decisions</b></summary>

| Decision | Why |
|---|---|
| Local embeddings in pgvector, in the same PostgreSQL | No extra database, no data leaves the PC to build the index |
| Top 3 chunks, citation "file · section", otherwise "not found" | Answers are checkable; no evidence, no answer |
| Fixed SQL queries and a read-only database user for the agent | The model cannot write or run arbitrary SQL |
| Small, cheap model (Claude Haiku) | Good enough for grounded answers; cost per answer in fractions of a cent |
| Report numbers by SQL, one model call for the text | Figures are exact; the model only explains them |
| Langfuse tracing is optional | Without keys or network, everything keeps working |
</details>

## 4. What I built

### The key finding: the index is part of the model

On the closing day, the evaluation first scored **19/20**. The model was not the problem: 4 chunks of the report-format document had not been reindexed, so the RAG was answering from an outdated index. After reindexing, **20/20**. Re-running the indexer twice adds nothing (40 chunks, 0 new, 0 deleted), so keeping it current is cheap.

**Lesson: a RAG is only as good as the freshness of its index; evaluate after every documentation change.**

Two more checks from the verification:
- **"Not found" works**: 3/3 questions outside the documentation were answered "not in the documentation", with no invented content.
- **Read-only is enforced by the database, not by the prompt**: an INSERT with the agent's database user is rejected. The model never writes SQL; it only chooses a lot or a period.

<details>
<summary><b>Step 1 · RAG with citations</b></summary>

Documentation (procedures, quality manual, report format, system docs) indexed with local embeddings into pgvector. Each answer uses the 3 most relevant chunks and cites them as "file · section". If the answer is not there, it says so. The cost of every call is logged.

Real run (asked in Spanish, translated here):

```text
Question: What happens if a photo comes out EMPTY?

EMPTY: the photo has no screw (empty tray, covered camera, part out of place).
An EMPTY photo does not raise an alert. The empty photo is recorded, inspection
continues, and it is counted in the inspection report (Results and measurements,
EMPTY row). No one needs to be notified and the line does not stop.

Sources:
  - referencia/manual.md · What OK, NOK and EMPTY mean in the system

Tokens: in 3766, out 226, cached 905 · cost US$ 0.00060 · max similarity 0.872 · claude-haiku-5-5
```
</details>

<details>
<summary><b>Step 2 · LangGraph agent</b></summary>

| Tool | What it does |
|---|---|
| Search docs | The RAG above |
| Query inspection data | Fixed SQL over the inspection tables, read-only user |
| Device status | A device is down after 3 missed heartbeats at its own interval; gateway and sensor data from BigQuery |

Real run (asked in Spanish, translated here):

```text
Question: What was the % NOK of lot SCR-261209-01 and what does the manual say to do?

Lot SCR-261209-01 had 84.9 % NOK (219 NOK of 258 parts, 39 OK, 0 empty), with an
alert at 14:00 against a 20 % threshold. [query_inspection]

What the manual says:
- Set the lot aside and identify it by its code. [referencia/manual.md · What to do if a lot has high NOK]
- Check 10 NOK parts by hand and note their defects. [same]
- If the parts are fine (false NOK), notify the inspection system owner; the lot
  continues with manual inspection. [same]
- If the defect is real, hold the lot until the quality lead releases it. [same]
- Find the cause with the shift supervisor and record it with the lot code. [same]

Tools: query_inspection, search_docs
Tokens: in 3099, out 531, cached 2326 · 2 Claude calls · cost US$ 0.00073 · claude-haiku-5-5
```

The number comes from the SQL tool and every step from the manual is cited: the model only puts them together.
</details>

<details>
<summary><b>Step 3 · Inspection report</b></summary>

One command produces the report for a lot or a time range, following a fixed format: numbers by SQL, one model call for diagnosis and recommendations, saved as Markdown, PDF and a database row. Example: lot SCR-261209-01, cost US$ 0.00106 (one model call). The numbers in the summary carry no citations because they come from SQL; procedure citations go in causes and recommendations.

<p align="center"><img src="../images/s4/report_page1.png" width="75%" alt="Inspection report, first page (excerpt)"></p>

Note: this lot is a **replayed** test lot, not real production, and temperature and humidity come from a simulated sensor. The high % NOK reflects the test conditions.
</details>

<details>
<summary><b>Step 4 · Evaluation and tracing</b></summary>

A 20-question evaluation set with expected source and section (goal: 80 %).

| Group | Score |
|---|---|
| Report format | 8/8 |
| Quality manual | 6/6 |
| Project docs | 3/3 |
| Not in the docs | 3/3 |
| **Total** | **20/20** · US$ 0.00989 |

History: 19/20 → 20/20 after fixing a badly framed question, then 19/20 → 20/20 on the closing day after reindexing. Agent test questions (documents, data, mixed) each used the right tool, with numbers matching the database view; cost US$ 0.0006–0.0008 per question. Traces in Langfuse show tokens, cost and retrieved chunks per answer. 134 automated tests, none of which call the model.

![Langfuse trace of an agent question](../images/s4/langfuse_trace.png)

<sub>Trace of the mixed agent question above (UI text in Spanish).</sub>

The trace shows where the time goes: **25.8 s** in total for the mixed question, of which the document search took **17.9 s**, the inspection query 2.1 s and the two model calls 1.4 s and 2.1 s. The model is not the bottleneck; retrieval is, and that is the next thing to optimize (cause not yet confirmed).
</details>

## 5. Outcome

- ✅ Document Q&A with citations, 20/20 on the evaluation set.
- ✅ Read-only agent over documents, inspection data and device status.
- ✅ Inspection report per lot in Markdown and PDF, ES/EN.
- ✅ Cost and traces per answer.
- ⏭️ Speed up document search (17.9 s of 25.8 s in the traced question); Reports page in the operator app; repeat with real sensors (temperature and humidity are simulated today).

**Next stage → S5 · Human approval:** two agents propose and review an action; only a person approves it.

<sub>Stack: LangGraph · Claude Haiku · pgvector · local embeddings · PostgreSQL · BigQuery · Langfuse</sub>
