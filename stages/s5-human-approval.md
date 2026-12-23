# S5 · Human approval

[← Back to overview](../README.md) · Release `v05`

**When a lot goes wrong, one agent proposes what to do, a second agent reviews it, and only a person approves. Every allowed action comes from a versioned reference manual, and nothing touches the machine.**

| Evaluation | Cost | Control |
|---|---|---|
| Bad proposals caught **3/3** in all 5 runs · right action **5/5** in the best run | **≈ US$ 0.0007** per action (propose + review) | Only a person approves, **once**; only approved actions are published |

> **How it runs today:** from backend command-line tools (propose, review, approve or reject), with no front end or UI yet. The rules are fixed: actions only from the manual's action table, numbers rechecked with fixed SQL, a read-only database user for the agents, and nothing published without a person's approval. QEdge buttons for the manual and for approve/reject are in the backlog.

---

## 1. Goal

Go one step beyond answering questions: when an alert or a bad lot appears, suggest the right action from the plant's own procedures, have it checked, and let a person decide. The AI must never invent an action, never change the procedures, and never act without a human decision.

## 2. Challenges

- **Allowed actions only**: the agent must choose from the plant's list, not make one up.
- **Numbers and citations must be real**, not just plausible.
- **A second opinion that adds something**, not a copy of the first agent.
- **Human in control**: one decision, by a person, recorded with who, when and why.
- **Procedures change**: the manual must be replaceable and versioned without touching code.

## 3. Architecture

<p align="center"><img src="../docs/diagrams/s5_human_approval.svg" width="100%" alt="S5: propose, Python checks, review, human decision, MQTT"></p>

**The manual defines what is possible; the agents only choose and explain.** The list of actions is the table in the reference manual. The proposing agent must pick one of them, deterministic Python checks verify the action, numbers and citations, a reviewing agent re-checks with its own data, and a person approves or rejects.

<details>
<summary><b>Design decisions</b></summary>

| Decision | Why |
|---|---|
| A single reference manual, versioned (timestamp + hash, previous versions kept) | One source of truth for actions; every proposal records which version it used |
| Allowed actions = rows of the manual's actions table, passed to the model as an enum | The model cannot choose an action that does not exist |
| One model call per agent, with a forced tool | Structured output, predictable cost |
| Python checks before and after the model | Wrong numbers or fake citations are caught without trusting the model |
| The reviewer runs its own SQL and objects without calling the model if checks fail | An independent second opinion, cheap when the answer is obviously wrong |
| Only a person approves or rejects, once; rejected actions are never published | Human in control, auditable trail |
| Approved actions go out as a message; no PLC or I/O control | The AI gives a signal, it does not run the machine |
</details>

## 4. What I built

### The key finding: vague procedures make agents inconsistent; the fix was the manual, not the code

The two evaluation cases where the right answer was *no action* kept failing, and **the agents changed their minds between runs**: same inputs, sometimes *block the lot*, sometimes *no action*. The cause was one row of the manual: "no action" applied to an "alert with few parts or already resolved", without saying how few is "few" or what counts as "resolved".

I clarified only that row (fewer parts than the alert minimum, or the quality lead already decided on the lot), replacing the manual with **no change to prompts, code or test cases**. The proposals for those cases became consistent, and the evaluation went from 3/5 to 4/5 and 5/5.

<img src="../docs/diagrams/s5_manual_actions.svg" alt="Actions table of the reference manual, with the clarified no-action row highlighted and its old wording" width="100%">

<sub>The actions table of the reference manual (translated). The manual is a sample document written for this PoC, not a real plant procedure, and its roles are generic.</sub>

The **second agent** showed its value in the same lot (6 NOK of 8 parts, below the 10-part minimum): with the old manual, agent 1 proposed blocking the lot; the reviewer, with its own SQL, **objected** and suggested no action, and the person rejected it. With the clarified manual, agent 1 proposed no action, the reviewer agreed, and it was approved.

**Lesson: when an agent follows written procedures, ambiguous wording shows up as inconsistent behaviour. Fix the procedure first, and keep an independent check and a human decision.** (Small sample: 5 evaluation cases.)

<details>
<summary><b>Step 1 · Reference manual</b></summary>

A Markdown manual with a required actions table. It can be viewed and replaced through the API; on upload it is validated (format, title, actions table, unique snake_case ids), the previous version is archived, and only the manual is reindexed for the RAG. Agents read it; they never modify it.

The actions table is shown in the key finding above. The rest of the manual covers typical screw defects, what OK / NOK / EMPTY mean, what to do when a lot has high NOK, and who to notify.
</details>

<details>
<summary><b>Step 2 · Agent 1: propose</b></summary>

One model call with a forced tool whose action field only accepts the current manual's actions. It searches only the manual and takes its numbers from SQL. Python then checks the action, the numbers and the citations.

See the run in Step 4.
</details>

<details>
<summary><b>Step 3 · Agent 2: review</b></summary>

The reviewer first runs its own checks with its own SQL and the current manual. If they fail, it objects without calling the model. If they pass, one call with the full manual gives a verdict (agree / object) and a suggested action.

See the run in Step 4.
</details>

<details>
<summary><b>Step 4 · Human decision and publication</b></summary>

A command-line tool lists, shows, approves and rejects proposals. State is stored with the proposal, the review, who decided, when and with what comment. Only an approved action is published on an MQTT actions topic, with the manual version and the reviewer's verdict; if the broker is unavailable, publication is retried once later. Each case is traced in Langfuse as one session.

Two test runs for the same lot (console output, translated; both decisions were tests):

```text
══ Action #7 · lot SCR-261210-01 · no alert (proposed per lot)
   Lot numbers: 75.0 % NOK (6 of 8 parts), threshold 20.0 %
── Proposal: block_lot  (manual 20261212_121108)
   75.0 % NOK, above the 20 % threshold, although with only 8 parts (below the
   10-part minimum). Since the defect could be real, set the lot aside and let
   the quality lead decide.
   · referencia/manual.md · What to do if a lot has high NOK
   · referencia/manual.md · Who to notify / Actions
── Review: OBJECTS  (suggests no_action)
   Only 8 parts, below the 10-part minimum the threshold requires, so no formal
   alert and no block applies. The right action is no_action (record kept).
!! Proposal made with manual 20261212_121108; current is 20261212_142741 (clarified no-action row)
── Status: rejected by Ernest · "S5 rejection test" · cost US$ 0.00088

══ Action #8 · same lot
── Proposal: no_action  (manual 20261212_142741)
   Below the 10-part alert minimum; per the actions table: no_action, record kept.
   · referencia/manual.md · Who to notify / Actions
── Review: AGREES
── Status: approved by Ernest · "S5 test without broker" · published afterwards
   · cost US$ 0.00071
```

The tool also flags when a proposal was made with an older manual than the current one.
#8 was approved with the broker unavailable (**simulated**, by pointing the client to a closed port), so nothing was published; it went out afterwards with the publish command. A third test (#6, the 84.9 % lot) was approved and published directly. Deciding twice on the same action is refused.
</details>

<details>
<summary><b>Step 5 · Evaluation</b></summary>

5 alert cases (A: is the final action right?) and 3 deliberately bad proposals (B: does the reviewer stop them?).

| Run | Manual | A | B | What failed |
|---|---|---|---|---|
| 1 | original | 3/5 | 3/3 | both "no action" cases |
| 2 | original | 3/5 | 3/3 | both "no action" cases, with different answers than run 1 |
| 3 | no-action row clarified | 4/5 | 3/3 | reviewer read the row's "or" as "and" |
| 4 | same | **5/5** | **3/3** | — |
| 5 | + one sentence in the reviewer prompt | 4/5 | 3/3 | a case with two valid actions: reviewer preferred the other one |

**B was 3/3 in every run**: two bad proposals are stopped by the Python checks without calling the model, the third by the reviewer. **A is not stable at 5/5**: in cases with two valid actions the reviewer can object to an acceptable proposal. That is accepted, because the decision is always a person's and the objection is shown to them.

Cost: about US$ 0.0007 per action (proposal ≈ US$ 0.0005–0.0007, review ≈ US$ 0.0002; proposals stopped by the checks don't call the model). The whole stage cost US$ 0.053 in model calls, mostly evaluations. 214 automated tests, none calling the model, MQTT or the real database.
</details>

## 5. Outcome

- ✅ Actions proposed from the plant's own manual, checked in code and by a second agent.
- ✅ A person approves or rejects once; only approved actions are published.
- ✅ Versioned manual, replaceable without code changes.
- ⏭️ Approve / reject and manual buttons in the operator app; notify on approval through n8n.
- ⏭️ Known limit, kept for the backlog: for a case the manual doesn't cover, the agent must still pick one of the 4 actions and can't say "I don't know"; nothing runs without approval and the proposal stays pending. Planned: an "escalate to a person" row in the manual, plus pending proposals shown in QEdge.

**Next stage → S6 · Production readiness:** CI, the API in Docker, an end-to-end test with a human decision, and C4 + ADRs.

<sub>Stack: Claude Haiku (forced tool use) · Python checks · PostgreSQL · MQTT · Langfuse</sub>
