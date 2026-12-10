# RCA Agent — Code-Level Call Chain ("who calls what, and what happens next")

Everything here is read from the repo (branch `develop`). Paths are relative to `rca_agent/`. Line numbers are approximate.
Read after docs 01–04. This doc answers, for each function: **who calls it → what it does line by line → what it returns → what runs next.**

---

## 0. Two entry paths, one graph

```
(A) HTTP/API path                                   (B) Temporal batch path
POST /nip/triage/events  (async, 202)               Schedule "rca-batch-hourly" cron "0 * * * *"
POST /nip/triage/rca     (sync)                      → RcaBatchWorkflow                (workers/rca_batch_worker.py ~L1453)
 gateway/routers/nip_triage.py                         → activity process_rca_for_ticket (~L739)
 → services/rca_service.py                               → _rerun_rca_for_post_check_bypass (~L548)
   handle_triage_events / handle_triage_rca_sync            │
   → _run_single_entity_rca (~L922)                         │  calls ran_rca_runnable.ainvoke(...) DIRECTLY
     → rca_agent_graph(run_config) (lead agent)             │
       → skill rca-generate-workflow                        │
         → sub-agent ran_rca_agent                          │
           → _SaverLoopGraph.ainvoke                        │
             → ran_rca_runnable.ainvoke  ◄──────────────────┘
                         │
                         ▼
            workflows/ran_rca_workflow.py  (the LangGraph)
```
All three provided traces are path **B** (no lead-agent spans under the root; metadata `lifecycle_stage=post_check_regeneration`).
Path A produces the same graph spans but with lead-agent / harness spans above `LangGraph`.

---

## 1. Path A — API → lead agent → graph

### 1.1 `gateway/routers/nip_triage.py`
* `triage_events(payload)` (POST `/nip/triage/events`, 202) → lazily imports and awaits `services.rca_service.handle_triage_events(payload)`.
* `triage_rca_sync(payload)` (POST `/nip/triage/rca`, 200/408) → `handle_triage_rca_sync(payload)`.
* `internal_legacy_triage` → `handle_internal_legacy_triage` (adapter proxy).

### 1.2 `services/rca_service.py`
* `handle_triage_events` / `handle_triage_rca_sync` (≈L200–300): validate payload (422 if no entity ids), mint `rca_unique_id`, persist the request + events, then
  `entity_date_pairs = _build_entity_date_pairs(...)`, `entity_events_map = _build_entity_events_map(...)`, `fallback_keys = _site_fallback_keys(...)` and
  `asyncio.gather(*[_run_single_entity_rca(eid, rca_unique_id, date, events=..., site_fallback=...) ...], return_exceptions=True)` under `asyncio.wait_for(..., SYNC_RCA_TIMEOUT_SECONDS)` (sync path).
* **`_run_single_entity_rca` (~L922)** — per-entity runner:
  1. `as_of_ts = normalize_as_of(...) or resolve_as_of(analysis_date)`; core devices are diverted to `run_core_entity_rca` (separate core-agent service).
  2. Build the prompt: `"Follow the rca-generate-workflow skill. Generate RCA for: {eid} on {date}. as_of_ts=… request_id=… \nTriggering events:\n  - <event_title> | type=… | classification=…"`.
  3. `set_as_of(as_of_ts)` (context var, `core/rca_clock.py`) so every tool is time-frozen.
  4. `rca_rec_id = uuid4()`; retry loop `for attempt in 1..MAX_RCA_RETRIES` (backoff `2**attempt` s).
  5. Each attempt: `create_rca_trace(...)` (Langfuse), `thread_id = f"{rca_unique_id}-{entity_id}"`, `run_config = make_rca_run_config(thread_id, rca_unique_id, rca_rec_id)` (run_name `rca-agent`), `graph = rca_agent_graph(run_config)`, `await graph.ainvoke({"messages":[HumanMessage(...)], "events": events}, config=run_config)`.
  6. Read back the structured RCA: `database.fetch_artifact(rca_unique_id, f"rca_structured:{entity_id}")` (fallback to the 7-digit gNB key if `site_fallback`), `restore_full_rows(...)` (re-inflates the causal input rows trimmed for DB), write Langfuse span output.
  7. Return `{entity_id, thread_id, agent_response, rca_structured, rca_rec_id, trace_id, error}`.
  **Next:** the caller converts it into a DB record/callback payload (`_structured_to_rca_record`) and POSTs to NS (unless disabled).

### 1.3 `agents/rca_agent_graph.py`
* `make_rca_run_config(...)` builds `{configurable:{thread_id, agent_name, subagent_enabled, rca_unique_id, as_of_ts}, context, metadata, tags, recursion_limit}`.
* `rca_agent_graph(run_config)` → `watchtower_harness.make_lead_agent(...)` with BUILTIN_SUBAGENTS `ran_rca_agent` and `rca_post_check_agent`; persona `agents/rca-agent/SOUL.md`; `_to_checkpoint_thread_id` maps the human thread id to a uuid5 for the Postgres checkpointer.

### 1.4 Lead agent skill `skills/public/rca-generate-workflow/SKILL.md`
* Phase 1: the LLM calls the sub-agent tool `ran_rca_agent` with a prompt containing `eid=<id>`, date, `request_id=<id>`.
* Phase 2: calls `rca_post_check_agent`; on `rca_regenerated` (or monitoring status stop) calls `ran_rca_agent` again.

### 1.5 `subagents/ran_rca/config.py`
* `RAN_RCA_CONFIG = SubagentConfig(name="ran_rca_agent", graph_factory=lambda: _ran_rca_graph, state_factory=_make_ran_rca_state, result_extractor=_extract_ran_rca_result, state_passthrough_keys=["events"], timeout_seconds=900)`.
* `_make_ran_rca_state(task_prompt)`: regex `request_id=([\w\-]+)` and `eid=([\w\-]+)` (fallback: a 6–11 digit run) → `{"input": prompt, "messages":[HumanMessage], "request_id", "entity_id"}`. **This is how `entity_id`/`request_id` get into graph state on path A** (they are not LLM-chosen JSON args, they are regex-parsed from the prompt).
* `_SaverLoopGraph.ainvoke`: restores `as_of_ts` from the prompt if the ContextVar did not propagate, then **hops to the event loop that owns the AsyncPostgresSaver** (`get_checkpointer_loop()`), because the saver's `asyncio.Lock` is loop-bound. Calls `ran_rca_runnable.ainvoke`.
* `_extract_ran_rca_result(state)` → `state["final_output"]` (the narrative text returned to the lead agent). The structured RCA is NOT returned; it goes via the artifact store (§9).

---

## 2. Path B — batch worker

### 2.1 `RcaBatchWorkflow` (~L1453)
Hourly schedule `0 * * * *` (registered at gateway startup via `register_rca_batch_schedule`, `gateway/lifespan.py`; the `config.yaml` comment saying "every 2h" is stale). It fetches eligible tickets (BQ activities with 5–10 min timeouts; `set_vrepair=false` uses the rec-index instead), dedups (`considering_latest_unique_tickets`), builds a territory/market map, and fans out one `process_rca_for_ticket` activity per ticket bounded by `MAX_CONCURRENT`.

### 2.2 `process_rca_for_ticket_activity` (~L739)
1. Registers the ticket in `an360_post_check_monitoring` (idempotent).
2. `predicted_status = item["status"]`. Opens a Langfuse trace (`attempt=1`, input "post-check for site … retrigger_reason=…").
3. **Deterministic mapping** (no LLM): `DEGRADED → RCA_REGENERATED, payload RCA_UPDATE`; `RESTORED → RCA_REGENERATED, RESOLVED`; `alarm_clear_time` set → RCA_REGENERATED + RESOLVED; else `KEEP_OPEN`. (The module docstring says the post-check *skill/agent* decides; the code actually uses the predicted status.)
4. If `RCA_REGENERATED`: `activity.heartbeat(...)` then `_rerun_rca_for_post_check_bypass(...)`.
5. NS callback is **skipped** when a regeneration ran (`ns_callback_status="SKIPPED"`), else gated by `NS_CALLBACK_MONITORING_FLOW_ENABLED` and market allow-list; then updates `an360_post_check_monitoring` + audit row.

### 2.3 `_rerun_rca_for_post_check_bypass` (~L548)
1. `as_of_ts = resolve_as_of(analysis_date)`.
2. `query = "Generate RCA for: {eid} on {date}. as_of_ts=… request_id=… eid=… ticket_id=… lifecycle_stage=post_check_regeneration retrigger_reason=<DEGRADED|RESTORED>"`.
3. `events = await database.fetch_events_for_entity(request_id, eid)` — events re-read from DB because this path bypasses the normal request flow.
4. `run_config`: `thread_id = agent_context_id` (the **same thread id as the original run → this is what lets `rca_analysis` find the previous RCA in the checkpoint**), `agent_name="rca-agent"`, `rca_unique_id`, `as_of_ts`; metadata incl. `lifecycle_stage`, `ticket_id`; tags `["post_check_regeneration","subagent:ran_rca_agent"]`; `recursion_limit=50`; Langfuse `CallbackHandler` attached.
5. `initial_state = StandardAgentState(input=query, messages=[HumanMessage], request_id, entity_id=eid, events=events)`.
6. `create_rca_trace(..., attempt=2, ...)` → root span.
7. `token = set_as_of(as_of_ts)`; `result_state = await ran_rca_runnable.ainvoke(initial_state, config=run_config)`; `reset_as_of(token)`.
8. `rca_structured = result_state["rca_structured"]` or re-read the artifact via `_fetch_device_artifact`.
9. Adds `rca_id, rca_rec_id` (new uuid4s), `previous_rca_rec_id`, `regenerated_from_ticket_id`, `regenerated_at`, `agent_context_id` → `regenerated_structured`.
10. Writes: Langfuse span output; `database.upsert_artifact(request_id, f"rca_structured:{eid}", ...)` (overwrites persist_rca's copy with the lineage-enriched one); `update_rca_completed(request_id, rca_response, user_id)`; `insert_rca_rec_index(...)`.

---

## 3. The graph itself (`workflows/ran_rca_workflow.py`)

### 3.1 State and wiring (~L5544–5578)
* The graph state class is **`StandardAgentState`** (`core/base_state.py`: `input, messages (add-accumulator), final_output, selected_skill_*, error_count, last_tool_error`, plus RCA fields used here: `request_id, entity_id, events, colocated_enodebs, transport_devices, neighbour_enodebs, resolved_site_id, colocation_resolution_failed, skill_results, ml_issue_prediction, evidence_signal, latest_diagnosis, recurring_event_info, neighbour_context, correlation_cluster, causal_input, causal_evidence, rca_structured, previous_rca_context`). `RCAThreadState` (`core/rca_thread_state.py`) is only the **lead agent's** state (adds `events`) — not the pipeline state.
* `StateGraph(StandardAgentState, output_schema=_RcaGraphOutput)`: the `ainvoke` response exposes only `request_id, entity_id, final_output, rca_structured, ml_issue_prediction, previous_rca_context, events`; everything else stays in checkpoints.
* `causal_input` / `causal_model` use narrow `input_schema`s (`CausalInputSchema`, `CausalModelSchema`) so they only read what they need.
* Edges:
```
START → topology_resolver
topology_resolver → data_collection | neighbour_analysis | historical_recurrence_check | causal_input   (4-way fan-out, same superstep)
causal_input → causal_model
data_collection → correlation_cluster
[correlation_cluster, neighbour_analysis, historical_recurrence_check, causal_model] → rca_analysis   (list form = join barrier)
rca_analysis → persist_rca → END
```
The join is deliberately a **list edge**: `correlation_cluster` finishes one superstep after its siblings, so four separate `add_edge`s would trigger `rca_analysis` twice.

* Module constants: `_STAGE1_SKILLS = ["ran-signal-skill","ran-kpi-performance-skill"]`; `TOOL_CALL_TIMEOUT_SECONDS` (env-driven) is the timeout used around every BQ/LLM call below.
* `_retry_on_transient(coro_factory, label, max_retries=3, base_delay=5.0)` wraps flaky LLM/BQ calls.

---

## 4. Node-by-node: caller → body → returns → next

### 4.1 `topology_resolver_node` (~L1812)
* **Called by:** LangGraph (entry point).
* **Reads:** `state.entity_id` (else regex on `state.input`), analysis date via `_extract_analysis_date`.
* **Does:** `asyncio.wait_for(fetch_colocated_nodes_bq(enodeb_id, date), TOOL_CALL_TIMEOUT_SECONDS)` (`tools/bigquery_client.py`).
* **Returns (success):** `colocated_enodebs, transport_devices, neighbour_enodebs, resolved_site_id, colocation_resolution_failed=False`.
* **Returns (failure/timeout/BQ error):** colocated = `[primary]`, `transport_devices=[]`, `colocation_resolution_failed=True` (no id → empty list + flag).
* **Next:** four parallel nodes (§3.1).

### 4.2 `dispatch_data_collection_node` (~L2655) — graph node name `data_collection`
* **Called by:** LangGraph after topology.
* **Step 1 — parse the prompt:** `_extract_analysis_date`; site id via three regexes (`site|enb|gnb|enodeb|gnodeb`, then incl. `eid`, then `RCA for:`); `ml_site_id = raw[:7]`, `_gnb_du = raw[7:]` for 11-digit gNB ids; `is_recurring` from `state.is_recurring` or keywords (recurring/repeat/re-open/escalat/ongoing/persistent) — **if recurring the KB Stage-1 is bypassed**; `event_titles` from `state.events`.
* **Step 2 — parallel fan-out (one `asyncio.gather` under one `wait_for(TOOL_CALL_TIMEOUT_SECONDS)`):**
  * `gather(*[_run_skill(name, state, loader, analysis_date) for name in _STAGE1_SKILLS], return_exceptions=True)`
  * `_kb_lookup_actions(...)` (§4.2.2)
* **Step 3 — assemble:** per skill result → `skill_status[name]="complete"` or `missing`; a **Stage 1 Data Collection Status** markdown table (signals status, KPI status, KB stage-1 prediction, KB ranked actions, watchlist) + a `PARTIAL DATA WARNING` line if a skill returned nothing; concatenates `## <Skill title>` sections into `combined`.
* **Step 4 — evidence signal:** takes `kb_result["evidence"]`; if missing → `UNKNOWN/UNKNOWN` with `fetch_errors=["kb_lookup_unavailable"]`; if `colocation_resolution_failed` and colocated not FOUND → force `colocated_status="UNKNOWN"` (+ error tag). Principle: **silence must never be read as "confirmed clean"**.
* **Returns:** `skill_results=[{"skill":"site_diagnostics","result":combined}]`, `ml_issue_prediction=kb_result`, `evidence_signal`, `latest_diagnosis`, `final_output=None`.
* **Next:** `correlation_cluster` (and, with the other branches, `rca_analysis`).
* **On overall timeout:** `skills_results=[]`, `kb_result=None` → continues with partial data.

#### 4.2.1 `_run_skill` (~L1700)
1. `loader.load_skill(name)` (`SKILL.md` parser; missing → `(name, "")`).
2. Append to the user input: `ANALYSIS DATE … You MUST pass end_date=…`, `as_of_ts=… Analysis window (UTC)` and, when colocation resolved (multi-node or transport present), a **COLOCATED SITE CONTEXT** block with per-tool instructions (e.g. `fetch_ebh_centile_thresholds: pass device_eid=<first transport device>`).
3. Build a fresh `StandardAgentState` carrying `selected_skill_*` and the topology lists (so the tool executor can inject them).
4. `await wait_for(_retry_on_transient(lambda: ran_agent_runnable.ainvoke(sub_state, config={"recursion_limit": 10})), TOOL_CALL_TIMEOUT_SECONDS)`; timeout → `(name, "")`.
5. Output = `result["final_output"]`, else the last AI message text (thinking blocks stripped).
6. `_extract_latest_diagnosis(messages)` pulls the `fetch_latest_diagnosis` tool result so it can be reused later (`latest_diagnosis` extras).
* **`ran_agent_runnable`** = `AgentOrchestrator(...).graph` (`workflows/run_ran_agent.py`): `agent_node → (tool_calls?) → tool_executor_node → agent_node …` until the LLM answers without tool calls. Reflection node optional (off).

#### 4.2.1a `agent_node` / `tool_executor_node` (`workflows/run_ran_agent.py`)
* `agent_node`: system prompt (data-collection only, "do NOT do RCA", ≤3000 chars) + skill SKILL.md + referenced knowledge files + `HumanMessage(state.input)` + prior messages; binds **only** `state.selected_skill_allowed_tools` (drops `fetch_ebh_centile_thresholds` if no transport devices); `await asyncio.to_thread(active_llm.invoke, messages)`; **completeness loop** up to `_COMPLETENESS_MAX_RETRIES` (env `RAN_AGENT_COMPLETENESS_RETRIES`, default 2): if no tool calls but some bound tool never called → `[MISSING TOOL CALLS]` nudge and re-invoke.
* `tool_executor_node`: validates/normalises each `tool_call`, **overrides args** (site id, dates, colocated nodes, transport devices, neighbours, `fuze_site_id`, `as_of_ts`), runs all ready calls with `asyncio.gather`, wraps outputs in `ToolMessage`, counts errors (`error_count`, `last_tool_error` fed back as `[ERROR] Previous tool call failed…`).
* LLM: `ChatLiteLLM("openai/gemini-3.7-flash", temperature=1.0, max_tokens=16384, reasoning_effort="medium").with_fallbacks([gemini-3.6-flash])`.
* This is what the `RunnableSequence` spans under `data_collection` are.

#### 4.2.2 `_kb_lookup_actions` (~L3015)
* **Called by:** `dispatch_data_collection_node` (inside the gather).
* Returns `None` if no `site_id`. If `as_of_ts` is given it calls `set_as_of(...)` (this coroutine is its own task inside gather, so the clock freeze does not leak).
* `asyncio.gather` (with `return_exceptions=True`) of: `fetch_apollo_alarms_bq_kb` (probable_cause variant), `fetch_nw_signals_bq`, `fetch_kpi_centile_recovery_bq`, `fetch_echo_outages_bq`, and `fetch_ebh_centile_thresholds_bq` (only when transport devices exist) — identical functions/args to the skills' tools, with colocated/transport/neighbour injection mirrored from `tool_executor_node`.
* Builds primary-vs-colocated evidence → `_compute_evidence_signal(...)` (~L2886): per source FOUND (rows) / EMPTY (successful empty read) / UNKNOWN (error).
* KB prediction: `advisor = get_kb_advisor()` (`ml/knowledge_base_advisor.py`): `normalize_event_flag(event_title)` → `noc_predict_from_sets(alarm_names, kpi_names, signal_names, …)` (4 tiers: expert → pair → single → ML/RF model); RRH-special fallback advisor if `has_evidence_coverage` fails; `noc_result_to_ranked` → ranked actions; `format_prompt_block(...)` builds the text blocks used in Stage 2.
* Returns dict with `stage1, watch, ranked_actions, matched_alarms/signals, prompt_block(s), evidence, raw_tool_outputs, kb_inputs`. Traced as `assrule-classifier` (≈0 s because the BQ results come from tasks already running; the trace span only wraps the scoring).
* **Next:** consumed in `dispatch_data_collection_node` (above) and later by `correlation_cluster_node` (`ml_issue_prediction.raw_tool_outputs`) and `rca_analysis_node`.

### 4.3 `correlation_cluster_node` (~L2400)
* **Called by:** LangGraph, after `data_collection`.
* **Reads:** `state.entity_id`, `_window_from_input(state.input)`, `state.ml_issue_prediction` (raw alarms/KPIs).
* **Does:** `database.fetch_corr_clusters_for_device(device_eid, start, end)` (tables `watchtower.aiwt_corr_*`); marks each symptom `active_in_window`.
  * **No candidates → returns `_no_cluster(...)` with NO LLM call** (this is why it is 0.3–0.8 s in all three traces).
  * Otherwise one small structured-output LLM call (`_taxonomy_llm.with_structured_output(_ClusterSelection)`) picks the best-matching `event_cluster_id` (or null), then `_finalize_cluster_selection(...)` validates the id against the candidates.
* **Fail-open:** DB/LLM errors → `_no_cluster(... error=...)`.
* **Returns:** `{"correlation_cluster": {...cluster_id, confidence, summary, window...}}`. **Next:** join → `rca_analysis`.

### 4.4 `neighbour_analysis_node` (~L2488)
* **Called by:** LangGraph, parallel after topology.
* If `state.neighbour_enodebs` is empty → returns `neighbour_context` with `no_neighbours_resolved=True` (no calls).
* Else `fetch_nw_signals_bq(end_date, neighbour_enodebs=...)` under timeout → keep rows whose `signal_name ∈ _NEIGHBOUR_SIGNAL_NAMES` → group by neighbour id → **`_summarize_neighbour_signals`** (~L2217): a plain LLM call that writes a narrative summary.
* Any failure/timeout → `fetch_failed=True`, empty signals.
* **Returns:** `{"neighbour_context": {neighbours_checked, signals, summary, no_neighbours_resolved, fetch_failed, artifact_name}}`. **Next:** join.
* In trace 2 this node took 14 s because the LLM summary ran (small call, 196 in / 91 out is consistent with it); in traces 1 and 3 it was 2.1 s / 1.2 s.

### 4.5 `historical_recurrence_check_node` (~L2097)
* **Called by:** LangGraph, parallel after topology.
* Needs `state.entity_id`; `check_historical_tickets_actions(device_eid, as_of_date)` (BQ vRepair history, bounded lookback `HISTORICAL_RECURRENCE_LOOKBACK_DAYS`) under timeout.
* `input_hash = sha256(json.dumps(past_tickets, sort_keys=True))`.
* **Cache:** `database.fetch_artifact("recurrence-check:{device_eid}", "latest")`; reused only if `input_hash` matches and the cached value already has `closeout_summary` and `trouble_tickets_open` (otherwise treated as stale and recomputed).
* Miss → **`infer_recurrence(current_event, past_tickets)`** (~L1983): one small LLM call normalising each ticket (`_PastIssueEntry`: issue_symptoms, event_type, action_taken, matches_current_event, was_real_corrective_action → `_RecurrenceResult`); **recurring/chronic are then derived in Python** from those per-ticket judgments (not LLM-asserted), preventing "chronic" from auto-resolved tickets.
* Adds `checked_at, input_hash, trouble_tickets_open/closed/total counts, lookback_days`; `upsert_artifact("recurrence-check:{device_eid}", "latest", {...})` (write failure non-fatal).
* **Returns:** `{"recurring_event_info": {...}}` or `None` on any failure. **Next:** join.

### 4.6 `causal_input_node` (~L2617) → `causal_model_node` (~L2646)
* **`causal_input_node`** (input schema `CausalInputSchema`): `device_id = raw[:7]`, `gnb_du = raw[7:]`; `_, window_end = _window_from_input(...)`; `run_time = window_end` as `"%Y-%m-%d %H:%M:%S"`; calls `tools.causal_predictor.build_causal_input(run_time, device_id, gnb_du, topology={colocated, transport, failed})` under `wait_for(PIPELINE_TIMEOUT_S + 30)` (`CAUSAL_PIPELINE_TIMEOUT_S`, default 300).
  * `build_causal_input` → `get_live_rows(...)`: (1) rows from `CAUSAL_INPUT_CSV` if set; (2) if `CAUSAL_INPUT_MODE=="rebuild"` → `causal_input_builder.build_rows` (the Python rebuild; `Unsupported` or failure → falls through); (3) else subprocess `scripts/run_live_pipeline.py --device-id … --run-time … [--gnb-du-id …] --output tmp.csv` in a thread (timeout `PIPELINE_TIMEOUT_S`) and CSV read. Then `site_matches(rows, device_id, du)` guards against rows for the wrong element.
  * Never raises: `{"available": False, "reason": ...}` on any problem. Then `causal_input.update(event_type_from_events(state.events))` — the event type (e.g. "Out of Service", "Antenna Alert", "Top Impaired Site", else `OTHERS`) comes from the triggering events' `event_type/event_sub_type/event_title`.
  * **Returns** `{"causal_input": {...rows...}}`.
* **`causal_model_node`** (input schema `CausalModelSchema` — sees only `causal_input`): `build_causal_model(ci)` → if not `available` → `{"available": False,...}`; else `run_predictor(rows, event_type)` (loads `ml/v4_et_predict_only/predict_causes_actions.Predictor` once under a lock; `predict_ticket` in a thread), `condense(result)` (top causes, effects, L1/L2/L3 historical action distributions), attaches `expert_rules.for_result(result)`.
  * **Returns** `{"causal_evidence": {...}}`. **Next:** join. Latency 0.1 s in traces means the predictor was warm and fast (or returned `available=False`; check `debug_info.causal_model_output`).

### 4.7 `rca_analysis_node` (~L3923) — Stage 2 (called as `bound_rca_analysis_node = partial(rca_analysis_node, llm=_rca_llm)`)
**Called by:** LangGraph once all four predecessor branches finish. **Reads:** `skill_results[0].result` (Stage 1 text), `ml_issue_prediction`, `evidence_signal`, `latest_diagnosis`, `recurring_event_info`, `neighbour_context`, `correlation_cluster`, `causal_evidence`/`causal_input`, `events`.

Order of operations:
1. **Previous RCA context** — `_fetch_previous_rca_context(request_id, entity_id, config)`: thread_id from config (`{request_id}-{entity_id}` fallback) → `ran_rca_runnable.aget_state({"configurable":{"thread_id": ...}})` → `snapshot.values["rca_structured"]` → `_condense_rca_structured(...)`; if the checkpoint has nothing → artifact store `rca_structured:{entity_id}`. *Read BEFORE `persist_rca` overwrites it.* First-ever RCA → `None`.
2. Load `ran-rca-skill` instructions (`skills/ran-rca-skill/SKILL.md`), fallback text if missing.
3. Merge causal evidence into `_ml_pred["causal"]` (`with_input_rows`), compute `_causal_opts = causal_l1_l2_options(...)` (top-N L1/L2 actions with %; `N_OPTIONS = 3`).
4. **Taxonomy load**: `issue_action_combined.json` (≈2.1 MB) cached globally in `_taxonomy_cache` under a double-checked async lock.
5. **KB → taxonomy suggestion** (`advisor.get_taxonomy_key(ranked_actions, taxonomy_keys)`) — carried forward as a hint only; **not** fed to Call 1.
6. **CALL 1 + catalog prep in parallel** (`asyncio.gather` under timeout): `_classify_either()` and `asyncio.to_thread(_prepare_catalog_sync, rca_skill, loader)`.
   * `_classify_either`: if `_causal_opts` → `_classify_issue_category_causal(...)` (~L3815): structured output `{l1_action, l2_action, category, confidence, reasoning, candidates}`; validators force L1/L2/category to be copied verbatim from the allowed lists (`_match_option`); two attempts; returns `(key, confidence, candidates, reasoning, l1, l2)` or `None`. On `None` (or no causal options) → `_classify_issue_category(collected_summary, taxonomy_keys, _taxonomy_llm, previous_taxonomy_key, previous_taxonomy_reasoning)` (~L3598), the Stage-1-text classifier that also sees the previous RCA's taxonomy key.
   * LLM: `_taxonomy_llm` = 3.7-flash (+3.6 fallback), `max_tokens=2048`.
   * **`llm_confidence = round(llm_confidence * 0.75, 4)`** (comment: "LLM tends to overstate certainty"). `category_confidence = that value`.
   * `_taxonomy_selection_debug = {source: "LLM-causal"|"LLM", matched_key, confidence, candidates, reasoning, kb_suggested_key, kb_suggested_confidence, (causal_l1_action, causal_l2_action, causal_options)}`; `_compute_taxonomy_divergence(previous_key, new_key, candidates)` → `diverged_from_previous`.
7. **Examples & catalog filtering:** for the chosen taxonomy key, load Issue→Action→Result worklog entries; if more than `_MAX_EXAMPLES`, **keyword-match** on the issue text using `_extract_stage1_keywords(collected_summary)`, sample matches, and **random-fill** the rest (`_rng.sample`); render grouped `Example N / Issue / Action / Result` blocks. Catalog is filtered (`_filter_action_catalog`, `_refilter_catalog_table`) to the taxonomy's issue type.
8. **Build the Call 2 message list** (system role from `ran-rca-skill` + dynamic blocks): triggering events, EVIDENCE CHECK (from `evidence_signal`, with a stricter colocated-only caveat), neighbour summary, recurrence/trouble-ticket disclosure (skipped if STRATOS is on), KB ranked actions (primary reference for action type/NBX) + causal-grounding block, **Causal Predictor Evidence** + **Expert Rules** steps, KB↔tool correlation instruction, missing-source notice, prior diagnosis (`_build_prior_diagnosis_message`), matched-category worklog examples, full action catalog, and the Stage-1 collected data as the human message.
9. **CALL 2:** `_valid_catalog_codes` = `Problem_Code`s whose `derived_Issue_Type` equals the taxonomy's catalog issue; `_rca_output_cls = _make_rca_output_model(codes)` (a subclass of `RCAOutput` with `catalog_problem_code` constrained to those codes); `llm.with_structured_output(cls).invoke(messages)` in a thread, wrapped in `_retry_on_transient` and `wait_for(TOOL_CALL_TIMEOUT_SECONDS)`. `llm = _rca_llm` (3.7-flash, `max_tokens=16384`, +3.6 fallback). If it returns nothing → early return `{"final_output": "RCA analysis failed…", "rca_structured": None}`.
10. **Deterministic post-processing, in this order:**
    1. `confidence = category_confidence` (overwrites the LLM's own number when `> 0`).
    2. `device_interface` overridden with Python-extracted sector:carrier pairs (`_main_node_sector_carrier_pairs` from raw alarm/KPI outputs, else `_extract_sector_carrier_pairs` from the Stage-1 text).
    3. `_fix_catalog_code` (~L829): if code not in catalog, substitute `_find_closest_catalog_entry`.
    4. `_enforce_evidence_backstop(rca_out, state.evidence_signal)` (~L926): hard override of action type/catalog code to the INFORM / NON-ISSUE row when evidence says nothing was found on primary and colocated (and NOT merely UNKNOWN); sets `evidence_backstop_triggered`.
    5. `_enforce_main_kpi_backstop(rca_out, ml_issue_prediction)` (~L1016): adds missing mandatory STILL_* KPI contributing factors for the main node.
    6. Em-dash stripping on all strings; narrative header label normalised (`"ML:"` → actual source label).
11. **STRATOS (Call 3)** only if `ENABLE_STRATOS_RESPONSE`; otherwise `target_nodes, observation, site_history_and_ticket_context, key_alarms_and_kpis, recommendations` are set to `None` (these keys exist but are null in the traces' output).
12. Build `structured_dict`, add `root_cause_description_formatted`, prefix triggering events into `root_cause_description`, then `debug_info = {topology(+neighbour_context), taxonomy_key_selection, nbx_source, expert_rules_used, previous_rca_context}`, `evidence_signal`, `latest_diagnosis`, `correlation_cluster`, `evidence_backstop_triggered`; if there was a previous RCA → `classification_history = _append_classification_history(previous_rca_context)` (snapshot with `superseded_at`, capped at 20).
13. **Returns** `{"final_output": narrative_report, "rca_structured": structured_dict, "previous_rca_context": ..., "messages":[AIMessage(name="RCAAgent")], "ml_issue_prediction": _slim_kb_result(...)}`.
* **Next:** `persist_rca`.

### 4.8 `persist_rca_node` (~L5411)
* **Called by:** LangGraph after `rca_analysis`. Pure Python.
* If no `rca_structured` → `{}`.
* `_resolve_artifact_key(state, config)`: from `config.configurable.thread_id` of the form `{36-char uuid}-{entity_id}`; else `state.request_id` / `state.entity_id` (or regex on the prompt).
* Sets `agent_context_id = thread_id`; builds `debug_info.kb_layer`, `causal_model_input`, `causal_model_output` (via `_slim_kb_result`, `split_input_output`).
* The stored copy carries **3 k-char-trimmed** causal rows (`trim_rows_for_db`, `DB_MAX_CELL_CHARS`); the **full rows are stashed in memory** (`stash_full_rows`, `_STASH_MAX = 200`) so the API path's `restore_full_rows` can re-inflate them when reading the artifact back in the same process.
* `database.upsert_artifact(request_id, f"rca_structured:{entity_id}", json)`; failure is logged, not raised.
* **Returns `{}`** → `END`. The caller (service or worker) then reads the artifact / `result_state["rca_structured"]`.

---

## 5. Sequence of one regeneration run (what the traces show), step by step

```
t=0      rca-agent span opens (create_rca_trace attempt=2)
t≈0      LangGraph.ainvoke                       — StandardAgentState(input=query, events=…)
t≈0–5    topology_resolver                       — BQ colocated/transport/neighbours
t≈5      ┌ data_collection ──────────┐  (4 branches start together)
         │  signal ReAct (≈20–24 s)   │
         │  KPI ReAct    (≈29–33 s)   │──► correlation_cluster (~0.3–0.8 s, LLM only if candidates)
         │  KB lookup (~0 s span)     │
         ├ neighbour_analysis (1–14 s)
         ├ historical_recurrence_check (14–18 s, LLM unless cache hit)
         └ causal_input (6–8 s) → causal_model (0.1 s)
t≈35–40  JOIN → rca_analysis
           aget_state(checkpoint)  → previous RCA
           Call 1 (5–14 s) ‖ catalog prep
           examples sampling, prompt assembly
           Call 2 (24–33 s, 35–48k tokens)
           post-processing (ms)
t≈69–86  persist_rca (0.1 s) → END
         worker: lineage fields, DB writes, skip NS callback
```

---

## 6. Where to look when something is wrong

| Symptom | Look at |
|---|---|
| Wrong/missing colocated or transport data | `topology_resolver_node`; `debug_info.topology.colocation_resolution_failed` |
| A Stage-1 report is empty | `_run_skill` timeout (`TOOL_CALL_TIMEOUT_SECONDS`); `skill_status` in the "Stage 1 Data Collection Status" table |
| LLM made up an id/date in a tool call | `tool_executor_node` arg overrides in `run_ran_agent.py` |
| Class says EMPTY but you expect data | `_compute_evidence_signal`; `fetch_errors` in `evidence_signal` |
| Causal block missing | `causal_input.available`/`reason`, `CAUSAL_INPUT_MODE`, pipeline timeout, `Unsupported` in the builder |
| Category flip between runs | `debug_info.taxonomy_key_selection` (`candidates`, `diverged_from_previous`), `debug_info.previous_rca_context`, `classification_history` |
| Confidence looks odd | it is exactly `Call 1 confidence × 0.75`; the Call 2 value is discarded (`rca_analysis_node` step 10.1) |
| Catalog code not what the LLM wrote | `_fix_catalog_code`, `_enforce_evidence_backstop` |
| Previous RCA not found in regeneration | thread_id must equal the original run's (`agent_context_id`); check checkpointer attached (`set_checkpointer`) |
| Artifact not found after run | key must be `rca_structured:{entity_id}` under `request_id`; `_resolve_artifact_key`; DU vs gNB-7-digit keys (`site_fallback`) |
