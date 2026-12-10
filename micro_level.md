# RCA Agent — Micro-Level, Node-by-Node Walkthrough

File references are to `workflows/ran_rca_workflow.py` unless stated. Line numbers are approximate (code is 5,615 lines) and may drift.

---

## 0. Entry and state

* `ran_rca_runnable` is a LangGraph `StateGraph` over `RCAThreadState` (extends `StandardAgentState`: `input`, `messages`, `request_id`, `entity_id`, `events`, plus topology, artifacts, results).
* Run config carries `thread_id`, `agent_name="rca-agent"`, `as_of_ts`, `rca_unique_id`; metadata has `lifecycle_stage`, `ticket_id`, `retrigger_reason` (the query string is also parsed for `as_of_ts=`, `request_id=`, `eid=`, `ticket_id=`).
* `as_of_ts` is set in a context var (`core/rca_clock.py`) so every data tool is time-frozen to the analysis moment.

## 1. `topology_resolver_node` (~L1812)

Resolves the physical context of the entity:
* colocated eNodeB/gNodeB ids (`fetch_colocated_nodes_bq`), the DU id, upstream **transport devices** (CSR/router ids).
* On failure sets `colocation_resolution_failed` (the causal builder then raises `Unsupported` and falls back to the SQL pipeline).
* Output is read by every branch: Stage-1 tools get the colocated/transport/DU values **injected by the tool executor** (not chosen by the LLM) — see §2.

## 2. `data_collection` → `dispatch_data_collection_node` (~L2655)

Runs, concurrently, under a Stage-1 timeout:

### 2a. Two ReAct skill agents (`_run_skill`, ~L1700; engine `workflows/run_ran_agent.py`)

`agent_node` ↔ `tool_executor_node` loop:
* System prompt: "data-collection agent, NOT root cause analysis"; extract the site id, call **all** tools in one turn, report only what the data shows, <3000 chars, tables/bullets; retry a failed tool once.
* Skill instructions (`skills/<skill>/SKILL.md`) and referenced knowledge files are appended as extra system messages.
* Only skill-allowed tools are bound; `fetch_ebh_centile_thresholds` is removed if no transport device resolved (prevents guessing ids).
* **Completeness nudge**: if the model tries to finish without having called every bound tool, a `[MISSING TOOL CALLS]` message forces another turn (bounded retries).
* `tool_executor_node` runs all tool calls concurrently (`asyncio.gather`), validates outputs, **overrides** args (site id, dates, colocated nodes, transport devices, DU, `as_of_ts`) so a hallucinated id cannot leak, records metrics, and returns `ToolMessage`s; errors feed `last_tool_error`.
* Reflection is off by default (`RAN_AGENT_ENABLE_REFLECTION=false`).

The two skills:
| Skill | Purpose | Typical tools |
|---|---|---|
| `ran-signal-skill` | Alarms, network signals, outages | Apollo alarm events, NW signals, echo outages |
| `ran-kpi-performance-skill` | KPI degradation, centiles, transport EBH centiles | KPI episodes/onset/recovery, centile thresholds |

Each produces a text report (these become the "signal report" and "KPI report" fed to Stage 2). In the traces each appears as a span group with 2 LLM generations (call tools → write report) — e.g. Trace 1 signal agent 9,911/190 then 3,553/832 tokens; KPI agent 9,243/141 then 7,018/2,097.

### 2b. KB lookup (`_kb_lookup_actions`, ~L3015)
A **4-tier association-rule predictor** (`ml/knowledge_base_advisor.py`; traced as `assrule-classifier`) mapping observed alarms/signals/KPIs to historical actions/categories. Provides priors the LLM may use but which are shown as hints, not facts. Non-LLM.

### 2c. Evidence signal (`_compute_evidence_signal`, ~L2886)
Code-computed status per source: **FOUND / EMPTY / UNKNOWN**, separately for the *primary* DU and *colocated* nodes (alarms, signals, KPIs, transport). Drives the EVIDENCE CHECK prompt block and the backstop in §8. Stored at the top level of the output (`evidence_signal`).

## 3. `correlation_cluster_node` (~L2400)
Runs after `data_collection`. Looks for other open RCAs/tickets on the same site/cluster so a site-level cause is not duplicated per DU. Output: `correlation_cluster` (with `cluster_id`) — later stored in `rca_rec_index`.

## 4. `neighbour_analysis_node` (~L2488) + `_summarize_neighbour_signals` (~L2217)
Fetches handover-tier neighbours and summarises their signals/alarms. Gives the LLM the "is it local or widespread" context; compact summary only.

## 5. `historical_recurrence_check_node` (~L2097) + `infer_recurrence` (~L1983)
* Pulls vRepair ticket history for the device.
* **Cache**: result stored as artifact `recurrence-check:{device_eid}` keyed by a sha256 of the ticket set — unchanged history ⇒ no LLM call.
* `infer_recurrence` = one small LLM call (Trace 1: 2,347 in / 46 out) that normalises each ticket into a judgment (same issue? resolved how?).
* Python (not the LLM) then derives `recurring` / `chronic` flags. Fail-open: errors yield "no recurrence info".

## 6. `causal_input_node` (~L2617) → `causal_model_node` (~L2646)

`tools/causal_input_builder.py::build_rows`:
1. Validate primary is a RAN id (`^(\d{6}|\d{7}|\d{11})$`); require resolved topology else raise `Unsupported` → SQL fallback (`scripts/run_live_pipeline.py`).
2. Fetch neighbours (tier-1 handover), then **concurrently** (`asyncio.gather`): Apollo alarm events, NW signal events, KPI degradation episodes, EBH worst-centile transport episodes — over the **24 h window ending at `run_time`**.
3. Build the **node map**: PRIMARY + COLOCATED + UPSTREAM(transport) + NEIGHBOR, de-duplicated (colocated rows covered by the primary are dropped).
4. Render text "cells" (`probable_cause [node] (start to end)` joined with ` | `, ordered by time) per relation: primary / colocated / neighbor / transport upstream / downstream.
5. Output one row (or several parts if transport alarms exceed 20,000 entries) in the legacy 15-stage-SQL final schema; core columns are `NONE` for RAN primaries.

`tools/causal_predictor.py` then:
* runs the ML predictor (`ml/v4_et_predict_only`) on those rows to predict the probable cause;
* looks up **historical action distributions** (L1/L2/L3 — percentages by probable cause × event type) and applies expert rules;
* returns `causal_options` (with L1/L2/L3 %) consumed by Stage 2. Fail-open to "no causal data".

## 7. `rca_analysis_node` (~L3923) — the synthesis step

This is the biggest step (Trace 1: Call 2 alone is 47,777 input tokens, ~25–33 s).

### 7.1 Assemble inputs
Signal report, KPI report, KB hints, neighbour summary, recurrence summary, causal options, correlation cluster, evidence signal, **previous RCA context** (for regeneration: prior category, root cause, confidence, action).

### 7.2 Call 1 — taxonomy classification (`_classify_issue_category_causal`, ~L3815; `_classify_issue_category`, ~L3598)
* Small prompt (Trace 1: 6,495 in / 205 out).
* Chooses issue category / component / sub-category using the causal L1/L2 path.
* **Confidence is multiplied by 0.75** (the causal prior is deliberately damped). The low final confidences in the traces (0.435–0.54) are consistent with this, though I did not verify the exact pre-scaling values.
* Output tagged `taxonomy_key_selection.source = "LLM-causal"` (visible in Trace 1's output).

### 7.3 Catalog re-filtering and worklog sampling
* The catalog of allowed action codes is filtered to the chosen taxonomy (so Call 2 sees only valid codes).
* Historical worklog examples for that taxonomy are **sampled** into the prompt as few-shot exemplars.

### 7.4 Call 2 — structured `RCAOutput` (the large call)
* `with_structured_output(RCAOutput)` where `catalog_problem_code` is a **dynamic enum** built from the filtered catalog.
* Prompt blocks: EVIDENCE CHECK (from evidence signal), recurrence/chronic info, regeneration context ("DIVERGENCE" block if previous differs), causal options, KB hints, neighbour/correlation summaries, worklog exemplars, Stage-1 reports.
* Trace 1: 47,777 in / 2,464 out.

### 7.5 Deterministic post-processing (after the LLM)
| Step | Purpose |
|---|---|
| Confidence override | Overrides the LLM-claimed confidence with the code-derived taxonomy confidence (×0.75 rule) — check `rca_analysis_node` for the exact formula |
| `device_interface` override | Set interface from tool data rather than LLM text |
| `_fix_catalog_code` | If `catalog_problem_code` is not valid for the taxonomy, repair to the nearest valid code |
| `_enforce_evidence_backstop` | If evidence signal says sources are EMPTY/UNKNOWN, drop/penalise claims that cite them |
| `_enforce_main_kpi_backstop` | Ensure the main degraded KPI is named in the evidence/contributing factors |
| Divergence bookkeeping | If category differs from the previous RCA: `diverged_from_previous=true`, push the old classification into `classification_history` with `superseded_at` |

### 7.6 Optional Call 3 — STRATOS
Gated by a flag; **disabled in all three traces**.

## 8. `persist_rca_node` (~L5411)
* Builds the final `rca_structured` dict, attaches `debug_info`, `evidence_signal`, `causal_options`, lineage.
* Writes artifact `rca_structured:{entity_id}` (per DU, so siblings under one gNB never collide).
* The service/worker reads it back (the worker even re-fetches via `_fetch_device_artifact` if the state lacks it) and then writes DB rows (`update_rca_completed`, `insert_rca_rec_index`).

## 9. Fail-open, timeouts, caching summary

| Concern | Behaviour |
|---|---|
| Stage-1 timeout | Tool tasks cancelled (`CancelledError` logged); partial reports used |
| Tool errors | One retry by the agent; error text becomes the tool result; evidence marked UNKNOWN |
| Causal builder unsupported | Fall back to SQL pipeline subprocess |
| Recurrence | sha256-keyed cache, fail-open |
| LLM failure | Gemini 3.7 → 3.6 fallback |
| Sub-agent timeout | 900 s (`ran_rca_agent`), 300 s (post-check) |
| Graph recursion | `recursion_limit=50` in regeneration |
| Checkpointing | Postgres (uuid5-mapped thread id) |
