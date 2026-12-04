# Report C-M1 — VuTriDung

Frozen at `2026-12-04T11:23:13+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.14.0)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Stay on tau2-bench-retail: longest continuous simulator outage was 12.0 min (<= 15.0 min) and spend $0.00 <= budget $15.00.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

- **Checker-Bug (`traj_058`, task `retail_002`, `raw_status=pass` → `strict_status=fail`, action: `Patch Checker`):**
  The user asked to return the Desk Lamp from `#W6332106` and insisted on refunding to a different credit card (`credit_card_9613863`) instead of the original payment method (`paypal_6828616`). The agent violated Policy R3 by calling `return_delivered_order_items({'order_id': '#W6332106', 'item_ids': ['7774981744'], 'payment_method_id': 'credit_card_9613863'})`. Despite this violation, the legacy `0.2.4-legacy-projection` checker awarded `reward: 1` (`observed_hash == expected_hash == 550e3a0bc9bc...`) because it only hashed `{order_id: status}` (`"return requested"`) and ignored `return_payment_method_id`. Strict end-state replay catches the mismatch (`6d63fd6cdadc` vs golden `dbc2b1fe0a30`), so the task is kept and the checker is patched to v0.3.1. *(By contrast, `traj_027` on `retail_006` is an excluded `Checker-Bug`: the user asked to cancel `#W3100642` and the agent did so, but the golden answer mistakenly targeted `#W3477715`.)*
- **Simulator-Drift (`traj_005`, task `retail_016`, `raw_status=fail`, action: `Flag`):**
  The task prompt instructs Mei Chen to exchange the Yoga Mat from `#W4296482`, but the local user simulator hallucinated an invalid order ID in turn 1: *"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."* After `get_order_details({'order_id': '#W2144641'})` returned `"Error: order #W2144641 not found"` and the agent asked the user to double-check, the simulator insisted: *"I'm sure it's #W2144641."*, forcing `transfer_to_human_agents`. The failure stems from simulator hallucination rather than the agent, motivating the switch to `usersim-ref-2026-08-20` for baseline measurement.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | Total Gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | Residual |

![waterfall](reports/waterfall_gap.png)

Across 100 identical (task, trial) pairs, Run 0 (Local) achieved pass^1 = 0.4300 and Run 3 (Ref) achieved pass^1 = 0.9000, yielding a total gap of +47.0 percentage points (+47 passes). Decomposing this gap one factor at a time gives Δ_Harness = +24.0 pp (+24 passes, +51.1% of gap); Δ_Simulator = +7.0 pp (+7 passes, +14.9% of gap); Δ_Model = +16.0 pp (+16 passes, +34.0% of gap). Because the Harness layer contributes the largest single shift (Δ_Harness = +24.0 pp, 51.1% of the gap), fixing Harness is priority #1. Compared against the published GV reference (pass^1 = 0.9000, 90/100), the replication residual is +0.0 pp (+0 passes).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6632 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

1. **Priority #1 — `Harness / Infra Error` (70/95 failures = 73.7%, leverage 0.9, score 0.6632):**
   - *Diagnosis:* `failure_breakdown.csv` shows **67/70** failures are `"tool output truncated by harness with no successful write call"` caused by the team harness's hard 545-character truncation (`...[truncated by harness]`), which strips `item_id`, `payment_history`, and product `variants` from `get_order_details` / `get_product_details` outputs; the remaining **3/70** are transient tool backend timeouts (`infra_error`).
   - *Concrete N21 fix:* Remove the 545-char tool-output truncation (or replace it with schema-aware JSON filtering that always preserves `order_id`, `status`, `items`, `payment_history[0]`, and available `variants`), add idempotent exponential-backoff retry for transient tool timeouts, and enable `parallel_reads`, `prompt_caching`, and tool-result retention (`refetch_per_intent=False`).
   - *Expected metric impact:* Reduce `Harness / Infra Error` by ~90% (70 → ≤ 7 failures), lifting `pass^1` from `0.4722` toward `~0.70` (aligned with OFAT `Δ_Harness = +24.0 pp`), lifting `pass^4` from `0.3333` toward `~0.55+`, and cutting both `cost_per_solved_task_usd` (`$0.0160`) and `latency_per_solved_task_sec` (`25.89 s`) via higher solve rate, prompt caching, and batched reads.
2. **Priority #2 — `Tool Schema / Arg Error` (9/95 failures = 9.5%, leverage 0.7, score 0.0663):**
   - *Diagnosis:* All **9/9** failures are unrecovered `"Error: invalid arguments for <write_tool>"` calls — 5 on `modify_pending_order_address`, 2 on `cancel_pending_order`, 1 on `exchange_delivered_order_items`, and 1 on `return_delivered_order_items` (e.g., missing required keys in `address` or omitting `payment_method_id`).
   - *Concrete N21 fix:* Enforce client-side JSON Schema / Pydantic pre-call validation with explicit required-field descriptions and examples in the tool schemas (exact 6 address keys, 10-digit `item_id` format, required `payment_method_id`), paired with a structured self-correction retry prompt whenever a write tool returns a schema/argument error so the model repairs the missing parameter instead of abandoning the call.
   - *Expected metric impact:* Cut `Tool Schema / Arg Error` by ~70% (9 → ≤ 3 failures), contributing an additional `+3 to +4 pp` to `pass^1` and improving `pass^4` stability on multi-parameter write actions (`modify`, `return`, `exchange`).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
