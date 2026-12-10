# RCA Agent — Macro-Level Overview

Sources: repo `rca_agent` (branch `develop`) and three Langfuse traces in `Downloads/rca_traces`.
Companion docs: `02_micro_node_walkthrough.md`, `03_trace_analysis.md`, `04_output_and_data_reference.md`.

---

## 1. What the system does

Given a RAN network entity (eNodeB/gNodeB DU, e.g. `00570170001`) that raised a ticket, the agent produces a **structured Root Cause Analysis (RCA)**:
issue category, root-cause statement, confidence, a catalog action code (e.g. `RAN-CF-AI-RAD`), contributing factors, evidence, and next-best action.
It is re-run later (post-check) when the device status changes (DEGRADED / RESTORED / alarm cleared), producing a *regenerated* RCA linked to the previous one.

## 2. The big picture

```
 ┌──────────────── ENTRY PATHS ────────────────┐
 │ A. API  (NIP triage router → services/rca_service.py::_run_single_entity_rca)
 │ B. Hourly/periodic Temporal worker (workers/rca_batch_worker.py)
 │      post-check of open tickets → regenerate RCA (attempt=2)
 │ C. Conversational lead agent (agents/rca-agent, skill rca-generate-workflow)
 └──────────────────────┬──────────────────────┘
                        ▼
        ┌────────────────────────────────────┐
        │  ran_rca_runnable  (LangGraph)     │   workflows/ran_rca_workflow.py
        │  state: RCAThreadState             │
        └────────────────────────────────────┘
```

### The LangGraph pipeline (this is what the traces show)

```
                         topology_resolver
                 ┌────────┬──────┴───────┬──────────────┐
                 ▼        ▼              ▼              ▼
          data_collection  neighbour_   historical_     causal_input
          (Stage 1)        analysis     recurrence_     │
                 │                      check           ▼
                 ▼                                   causal_model
          correlation_cluster                           │
                 └────────┴───────────┬────────────────┘
                                      ▼   (join: waits for all 4 branches)
                                 rca_analysis        (Stage 2: LLM Call 1 + Call 2 + backstops)
                                      ▼
                                 persist_rca  → END
```

Graph wiring (`ran_rca_workflow.py` ~L5544–5578): entry = `topology_resolver`; it fans out to four branches; `add_edge([correlation_cluster, neighbour_analysis, historical_recurrence_check, causal_model], "rca_analysis")` is the fan-in join.

| Stage | Node(s) | Job | LLM? |
|---|---|---|---|
| 0 | `topology_resolver` | Resolve colocated nodes, transport devices, DU id | no (BQ) |
| 1 | `data_collection` | Two ReAct skill agents (signals, KPIs) + KB association-rule lookup | yes (cheap, tool loops) |
| 1 | `correlation_cluster` | Group with other tickets/entities in the same cluster | no |
| 1 | `neighbour_analysis` | Summarise neighbour signals | mostly no |
| 1 | `historical_recurrence_check` | vRepair ticket history → recurring/chronic judgement | 1 small LLM call |
| 1 | `causal_input` → `causal_model` | Build 24h evidence rows; ML predictor + historical action distributions | no LLM (ML) |
| 2 | `rca_analysis` | Taxonomy classification (Call 1) + structured RCA (Call 2) + deterministic post-processing | 2 big LLM calls |
| 3 | `persist_rca` | Write `rca_structured:{entity}` artifact, lineage/history | no |

**Design principle:** gather evidence in parallel with narrow, cheap agents → fuse everything in ONE synthesis step → apply deterministic code guardrails (confidence caps, catalog-code repair, evidence backstops) after the LLM.

## 3. Lead agent + sub-agent wrapper (conversational path)

`agents/rca_agent_graph.py` registers two harness sub-agents under a lead agent built with `watchtower_harness.make_lead_agent`:

* `ran_rca_agent` — wraps `ran_rca_runnable` (`subagents/ran_rca/config.py`). Timeout 900 s (`config.yaml`).
* `rca_post_check_agent` — post-check decision agent. Timeout 300 s. Decisions: `resolved | rca_regenerated | keep_open`.

Lead-agent skill `skills/public/rca-generate-workflow/SKILL.md`:
* **Phase 1** run `ran_rca_agent`.
* **Phase 2** run `rca_post_check_agent`; if it returns `rca_regenerated` (or monitoring status = stop) call `ran_rca_agent` again to regenerate.

Persistence: Postgres checkpointer (`config.yaml`); the thread id is mapped to a uuid5 for the checkpoint (`_to_checkpoint_thread_id`). Summarisation kicks in at 30 messages (keep 10). Loop detection warns at 3 repeats, hard stop at 5.

## 4. The two re-run mechanisms

1. **API/initial**: `services/rca_service.py::_run_single_entity_rca` → runs the graph, retries, reads back artifact `rca_structured:{entity}`.
2. **Batch post-check** (`workers/rca_batch_worker.py`, Temporal):
   * `process_rca_for_ticket_activity` maps the *predicted* device status deterministically:
     `DEGRADED → RCA_REGENERATED / RCA_UPDATE`; `RESTORED → RCA_REGENERATED / RESOLVED`; alarm_clear_time present → regenerate + RESOLVED; otherwise `KEEP_OPEN`.
   * `_rerun_rca_for_post_check_bypass` calls `ran_rca_runnable.ainvoke` **directly** with a query like
     `Generate RCA for: <eid> on <date>. as_of_ts=… request_id=… eid=… ticket_id=… lifecycle_stage=post_check_regeneration retrigger_reason=DEGRADED|RESTORED`,
     tags `["post_check_regeneration","subagent:ran_rca_agent"]`, recursion_limit 50, Langfuse trace `attempt=2`.
   * Tools are frozen at `as_of_ts` (`core/rca_clock.py`) so the regeneration sees data "as of" the analysis date, not now.
   * Result gets new `rca_id` / `rca_rec_id`, `previous_rca_rec_id`, `regenerated_from_ticket_id`; stored as artifact, in the RCA response row, and in `rca_rec_index`.
   * NS callback is **skipped by design** when regeneration happened (`ns_callback_status = SKIPPED`).

All three traces provided are this regeneration path (metadata `lifecycle_stage=post_check_regeneration`, retrigger reason DEGRADED/RESTORED).

## 5. The three traces at a glance

| | Trace 1 `29f745…` | Trace 2 `301ec…` | Trace 3 `a602d…` |
|---|---|---|---|
| Entity | 00570170001 | 00575770001 | 00098720001 |
| Ticket | VW04318150 | VW04318320 | VW04318233 |
| Retrigger reason | DEGRADED | RESTORED | DEGRADED |
| Wall time | 69.3 s | 74.3 s | 86.4 s |
| Tokens | 129,604 | 114,657 | 131,324 |
| Final category | HARDWARE_FAILURE | INTERFERENCE | HARDWARE_FAILURE |
| Component | Radio Unit | Antenna | xNB |
| Catalog code | RAN-CF-AI-RAD | RAN-IF-AI-ANT | RAN-CF-AI-XNB |
| Confidence | 0.54 | 0.435 | 0.4875 |
| Changed vs previous RCA | INTERFERENCE (0.6375) → HARDWARE_FAILURE | — | INTERFERENCE → HARDWARE_FAILURE |

Detail in `03_trace_analysis.md`.

## 6. Architecture doc vs reality (important)

`docs/ARCHITECTURE.md` describes a **4-stage hypothesis-driven design**: Stage 0 triage inline, parallel alarm/KPI/healthcheck sub-agents, conditional killer-UE / neighbour / transport / spike verifier sub-agents, Celery + Redis queues, `maintenance_context_flag`, `killer_ue_flag`.
The **implemented** system is different:

* A single LangGraph (`ran_rca_workflow.py`) with topology → parallel fan-out → join → synthesis → persist.
* Stage 1 "sub-agents" are two ReAct *skills* (`ran-signal-skill`, `ran-kpi-performance-skill`) run by `run_ran_agent.py`, not alarm/KPI/healthcheck agents.
* There are no killer-UE / neighbour-verifier / transport-verifier sub-agents; neighbour and transport info enters through `neighbour_analysis`, topology and the causal input.
* Orchestration is Temporal (batch worker) + FastAPI, not Celery.
* The causal ML model, KB association-rule classifier, recurrence check and the evidence backstops do not appear in the architecture doc at all.

Treat `ARCHITECTURE.md` as a roadmap/aspiration; treat the code and traces as truth.

## 7. Models and observability

* Stage-1 agents and Stage-2 calls use `ChatLiteLLM` with `openai/gemini-3.7-flash`, falling back to `gemini-3.6-flash` (`with_fallbacks`), temperature 1.0, `reasoning_effort=medium`, max 16,384 output tokens, via the Vegas gateway.
* Lead agent model in `config.yaml`: Gemini 3.7 Flash (`ChatGoogleGenerativeAI`, temp 0.3, 600 s timeout, 2 retries).
* Tracing: Langfuse (`create_rca_trace`, `CallbackHandler`); inputs/outputs masked by `core/trace_mask.py` (this is why span I/O in the exported traces is redacted); Galileo callbacks attached to LLMs; token usage tracked incl. prompt-cache reads.

