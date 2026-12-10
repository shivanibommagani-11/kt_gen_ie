# RCA Agent — Trace Analysis (3 Langfuse traces)

Numbers below are from the exported trace JSON (latency in seconds; tokens = input/output). Span inputs/outputs in the export are **masked** (`core/trace_mask.py`), so *what the prompts said* comes from the code (see doc 02), while *what ran, how long, and how many tokens* comes from the traces.

All three traces share this structure:

```
rca-agent (SPAN, root)
└─ LangGraph
   ├─ topology_resolver
   ├─ data_collection ──┬─ RunnableSequence  (signal skill ReAct agent)
   │                    ├─ RunnableSequence  (KPI skill ReAct agent)
   │                    └─ assrule-classifier (KB lookup)
   ├─ correlation_cluster      (after data_collection)
   ├─ neighbour_analysis
   ├─ historical_recurrence_check ── RunnableWithFallbacks → ChatLiteLLM (infer_recurrence)
   ├─ causal_input
   ├─ causal_model             (after causal_input)
   ├─ rca_analysis ──┬─ RunnableWithFallbacks → ChatLiteLLM  (Call 1: taxonomy)
   │                 └─ RunnableWithFallbacks → ChatLiteLLM  (Call 2: structured RCA)
   └─ persist_rca
```
Branch nodes run in parallel, so the sum of node latencies exceeds wall time.

---

## Trace 1 — `29f745…` — ticket VW04318150, entity 00570170001, DEGRADED

Wall 69.3 s, 129,604 tokens. Result: **HARDWARE_FAILURE / Radio Unit / RAN-CF-AI-RAD, confidence 0.54** (previous RCA: INTERFERENCE, 0.6375).

| Node | Latency | Notes |
|---|---|---|
| topology_resolver | 4.6 s | BQ colocated/transport lookup |
| causal_input | 7.8 s | 4 concurrent BQ fetches |
| causal_model | 0.1 s | predictor + distribution lookups, no LLM |
| historical_recurrence_check | 14.2 s | includes 3.8 s LLM `infer_recurrence` (2,347/46) |
| neighbour_analysis | 2.1 s | |
| data_collection | 29.7 s | signal agent 20.8 s, KPI agent 29.4 s (parallel), KB lookup ~0 s |
| correlation_cluster | 0.3 s | |
| rca_analysis | 34.2 s | Call 1 5.4 s (6,495/205) + Call 2 28.7 s (47,777/2,464) |
| persist_rca | 0.1 s | |

Stage-1 LLM calls: signal agent 9,911/190 (5.2 s) then 3,553/832 (10.0 s); KPI agent 9,243/141 (4.7 s) then 7,018/2,097 (14.5 s).
Critical path ≈ topology 4.6 + data_collection 29.7 + correlation 0.3 + rca_analysis 34.2 ≈ 69 s — matches wall time.

## Trace 2 — `301ec…` — ticket VW04318320, entity 00575770001, RESTORED

Wall 74.3 s, 114,657 tokens. Result: **INTERFERENCE / Antenna / RAN-IF-AI-ANT, confidence 0.435**.

| Node | Latency | Notes |
|---|---|---|
| topology_resolver | 5.9 s | |
| historical_recurrence_check | 18.2 s | LLM calls 3.8 s (2,626/107) and a 7.9 s call (196/91) |
| causal_input | 8.0 s | |
| neighbour_analysis | 14.0 s | slowest neighbour step of the three (the trace also shows a small 196/91-token LLM call at this level; I could not confirm from masked I/O which node owns it) |
| data_collection | 31.1 s | signal agent 23.8 s, KPI agent 31.0 s |
| correlation_cluster | 0.8 s | |
| rca_analysis | 35.9 s | Call 1 11.1 s (6,484/206) + Call 2 24.5 s (35,582/2,354) |
| persist_rca | 0.1 s | |

Smaller Call-2 prompt (35.6k vs 47.8k tokens) → fastest Call 2. Total tokens lowest of the three. A RESTORED retrigger: the agent analyses the incident that has now cleared, consistent with a lower confidence.

## Trace 3 — `a602d…` — ticket VW04318233, entity 00098720001, DEGRADED

Wall 86.4 s (slowest), 131,324 tokens. Result: **HARDWARE_FAILURE / xNB / RAN-CF-AI-XNB, confidence 0.4875** (previous: INTERFERENCE).

| Node | Latency | Notes |
|---|---|---|
| topology_resolver | 5.0 s | |
| historical_recurrence_check | 17.9 s | 6.0 s LLM (3,481/402) |
| causal_input | 5.9 s | |
| neighbour_analysis | 1.2 s | |
| data_collection | 33.0 s | KPI/signal agents had 3 generations incl. 21.5 s (4,604/1,547) and 10.9 s (4,226/892) |
| correlation_cluster | 0.4 s | |
| rca_analysis | 47.6 s | Call 1 14.1 s (5,402/220) + Call 2 33.4 s (48,155/3,049) |
| persist_rca | 0.1 s | |

Largest Call 2 input (48k) and output (3k) → the longest synthesis step → the slowest trace.

---

## Cross-trace comparison

| Metric | T1 | T2 | T3 |
|---|---|---|---|
| Wall time | 69.3 | 74.3 | 86.4 |
| data_collection | 29.7 | 31.1 | 33.0 |
| rca_analysis | 34.2 | 35.9 | 47.6 |
| Call 2 in/out tokens | 47,777 / 2,464 | 35,582 / 2,354 | 48,155 / 3,049 |
| Call 2 latency | 28.7 | 24.5 | 33.4 |
| Total tokens | 129,604 | 114,657 | 131,324 |
| Category | HARDWARE_FAILURE | INTERFERENCE | HARDWARE_FAILURE |
| Confidence | 0.54 | 0.435 | 0.4875 |

## Bottlenecks and observations

1. **`rca_analysis` Call 2 is the single largest step** (24–33 s, ~36–48k input tokens). It is ~35–40 % of wall time. Prompt trimming (worklog examples, Stage-1 report size) and prompt caching are the main levers.
2. **`data_collection` is the second block (~30 s)**, bounded by the slower of the two ReAct agents (each = tool call turn + report-writing turn, the report turn being 10–21 s because it emits up to ~2k tokens).
3. **Parallelism works**: `causal_input`, `historical_recurrence_check`, `neighbour_analysis` finish inside the `data_collection` window, so they are off the critical path. `historical_recurrence_check` (14–18 s) is the longest of those and has headroom of ~12–15 s before it would start to matter.
4. `causal_model` (0.1 s) and `persist_rca` (0.1 s) are negligible. `correlation_cluster` is sub-second.
5. **Why the category flipped in T1 and T3 (INTERFERENCE → HARDWARE_FAILURE):** a regeneration re-runs the whole pipeline at a new `as_of_ts` with the previous RCA supplied as context. New evidence (alarms/KPI/signals in the window, causal option distributions) moved the classification; the code records this as `diverged_from_previous`, pushes the old classification into `classification_history` with `superseded_at`, and sets `previous_rca_rec_id`. T2 (RESTORED) kept INTERFERENCE. I did not verify which specific alarms drove each flip — the masked span I/O doesn't expose that; check `debug_info`/`evidence_signal` in each trace's final output.
6. **Confidence is low in all three (0.435–0.54)**, consistent with the ×0.75 taxonomy damping and evidence-backstop caps; confidence from this pipeline should be read as ordinal, not calibrated probability.
7. Models: every LLM span is `openai/gemini-3.7-flash`; no fallback to 3.6 occurred in these traces. STRATOS Call 3 is absent (disabled).
8. The root span is named `rca-agent` and metadata marks `lifecycle_stage=post_check_regeneration`; this is the Temporal batch worker's direct call to the graph (`attempt=2`), not the lead-agent conversational path.

## How to read a trace yourself
* Root span `rca-agent` → `LangGraph` → one CHAIN span per node.
* `RunnableSequence` under `data_collection` = the ReAct agents; `assrule-classifier` = KB lookup.
* Under `rca_analysis` the first `RunnableWithFallbacks` (smaller, ~6k tokens) is Call 1; the second (35–48k) is Call 2.
* Final trace `output` is a **double JSON-encoded** string (`json.loads` twice); `evidence_signal` is top-level, `debug_info` holds the divergence info; trace `metadata` is also a JSON string.
