# RCA Agent — Output & Data Reference

Verified against `RCAOutput` in `workflows/ran_rca_workflow.py` (~L109) and the final trace output of trace `29f745…`.

## 1. Final `rca_structured` keys (from the trace)

```
equipment_type, rca_action_type, issue_type, device_eid, root_cause_description,
triggering_event_acknowledgement, confidence, nbx_recommendation, contributing_factors,
device_interface, catalog_problem_code, catalog_selection_reasoning, request_id, target_nodes,
observation, site_history_and_ticket_context, key_alarms_and_kpis, recommendations,
root_cause_description_formatted, debug_info, evidence_signal, latest_diagnosis,
correlation_cluster, evidence_backstop_triggered, classification_history,
rca_id, rca_rec_id, previous_rca_rec_id, regenerated_from_ticket_id, regenerated_at, agent_context_id
```
Keys up to `catalog_selection_reasoning` (plus several others) come from the LLM's structured `RCAOutput`; the rest are added or overridden in code (`debug_info`, `evidence_signal`, backstop flag, lineage, ids).

### LLM-produced fields (`RCAOutput`)
| Field | Meaning / constraint |
|---|---|
| `equipment_type` | From the action catalog (e.g. xNB, Radio Unit, Antenna, Cell Site Router) |
| `rca_action_type` | One of `DISPATCH/REPLACE`, `HARDWARE_RESET`, `PARAMETER/SOFTWARE`, `AUDIT/INSPECTION`, `Site Modification / Design Change`, `INFORM`. `INFORM` only when there is no data at all for the device AND its colocated nodes (maps to `NOI-NO-IM-NFE`, NON-ISSUE) because engineers treat it as "close the ticket" |
| `issue_type` | One of `OUTAGE, COVERAGE, HARDWARE_FAILURE, ENVIRONMENTAL_INFRASTRUCTURE, ACCESSIBILITY_RELIABILITY, NETWORK_CONFIG_DESIGN, INTERFERENCE, CONGESTION, MOBILITY_HANDOVERS, VOICE_MULTIMEDIA, NON_ISSUE` |
| `root_cause_description` | One-sentence root cause. Never says "site is normal"; pairs alarm codes with their `alarm_text`; handles echo-outage cases (primary vs neighbour); states "could not be determined – audit recommended" when evidence is insufficient |
| `triggering_event_acknowledgement` | Exactly two plain-English sentences: the event (start time as `16 Nov 2026, 20:08 UTC`, still active/cleared) + "The analysis points to … as the most likely cause" |
| `confidence` | 0–1; the pipeline **overrides** it with the final computed value |
| `nbx_recommendation` | ≤5 action steps verbatim from the catalog; never mentions "KB" |
| `catalog_problem_code` | e.g. `RAN-CF-AI-RAD`; constrained to a dynamic enum, repaired by `_fix_catalog_code` |
| `catalog_selection_reasoning`, `contributing_factors`, `observation`, `key_alarms_and_kpis`, `recommendations`, … | Narrative/evidence fields |

### Code-added fields
| Field | Source |
|---|---|
| `evidence_signal` | `_compute_evidence_signal` (see §3) |
| `evidence_backstop_triggered` | `_enforce_evidence_backstop` fired |
| `debug_info` | `topology`, `taxonomy_key_selection`, `nbx_source`, `expert_rules_used`, `previous_rca_context` (keys seen in trace 1) |
| `correlation_cluster` | `correlation_cluster_node` (has `cluster_id`) |
| `latest_diagnosis` | `fetch_latest_diagnosis` tool |
| `classification_history` | Superseded earlier classifications, each with `superseded_at` |
| `rca_id`, `rca_rec_id`, `agent_context_id` | Assigned at persist / regeneration |
| `previous_rca_rec_id`, `regenerated_from_ticket_id`, `regenerated_at` | Regeneration lineage (batch worker) |

## 2. `debug_info`
* `topology` – colocated nodes, transport devices, DU, resolution failures.
* `taxonomy_key_selection` – which taxonomy key was chosen and `source` (`"LLM-causal"` in trace 1), i.e. Call 1's outcome.
* `nbx_source` – where the recommended action steps came from (catalog / KB / historical).
* `expert_rules_used` – causal-model expert rules that fired.
* `previous_rca_context` – the prior RCA supplied to this regeneration (category, root cause, confidence, …); with `diverged_from_previous` bookkeeping when the new category differs.
* Trace 1 also carries `causal_options` (L1/L2/L3 historical action percentages by probable cause × event type).

## 3. `evidence_signal` (real example, trace 1)
```json
{
 "primary_status": "FOUND", "colocated_status": "FOUND",
 "primary_status_active": "FOUND", "colocated_status_active": "FOUND",
 "primary_count": 15, "colocated_count": 6,
 "per_source": {
   "alarms":   {"status":"FOUND","primary_count":1, "colocated_count":0},
   "signals":  {"status":"FOUND","primary_count":3, "colocated_count":0},
   "kpis":     {"status":"FOUND","primary_count":11,"colocated_count":6},
   "outages":  {"status":"EMPTY","primary_count":0, "colocated_count":0},
   "ebh_kpis": {"status":"EMPTY","primary_count":0, "colocated_count":0}
 },
 "fetch_errors": []
}
```
Status vocabulary: `FOUND` (data present), `EMPTY` (queried OK, nothing), `UNKNOWN` (fetch failed/timed out). `EMPTY` and `UNKNOWN` must not be treated the same: absence of evidence vs. no evidence available. Consumed by the EVIDENCE CHECK prompt block and the evidence backstop.

## 4. Stored artifacts (Postgres artifact store, keyed by request id)
| Key | Content | Written by |
|---|---|---|
| `rca_structured:{device_eid}` | Final structured RCA, per DU | `persist_rca_node`; overwritten by regeneration (`upsert_artifact`) |
| `recurrence-check:{device_eid}` | vRepair ticket-history judgments, cached under a sha256 of the ticket set | `historical_recurrence_check_node` |

DB rows touched by the batch regeneration path: `an360_rca_nbx_process` (`update_rca_completed`, response JSON containing `rca_outputs`, `post_check_regeneration`), and the RCA record index (`insert_rca_rec_index` with `rca_rec_id`, `device_eid`, `agent_context_id`, `cluster_id`).

## 5. Regeneration lineage
```
RCA #1 (rca_rec_id = A)
   │  device status → DEGRADED / RESTORED / alarm cleared
   ▼
RCA #2 (rca_rec_id = B, previous_rca_rec_id = A, regenerated_from_ticket_id = <ticket>,
        regenerated_at = check_time, classification_history = [{#1 category, superseded_at}])
```
`post_check_regeneration` in the response row records `ticket_id`, `previous_rca_rec_id`, `new_rca_id`, `new_rca_rec_id`, `check_time`, `ns_callback_status="SKIPPED"`.

## 6. Causal input row schema (for reference)
One row per `part_no`, columns: `trigger_id, extracted_id, device_domain, enodeb_id, gnb_du_id, window_start, window_end` (24 h), `part_no, total_parts`, then text cells for `{primary,ran_colocated,ran_neighbor,transport_upstream,transport_downstream,core_upstream,core_downstream} × {kpis,signals,alarms}`. Missing = `NONE` / `NO_PRIMARY_KPIS|SIGNALS|ALARMS`. Entry format: `<NAME> [<node/sector/carrier>] (<start> to <end>)`, separated by ` | `. Source: `tools/causal_input_builder.py`.
