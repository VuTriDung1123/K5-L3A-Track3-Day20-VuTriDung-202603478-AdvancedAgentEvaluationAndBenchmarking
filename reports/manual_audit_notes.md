# Manual Audit Notes (Pre-Detector Hand Inspection)

Manually inspected 7 trajectories from `calibration/retail_60_trajectories.jsonl` before implementing the automated Block 1 detectors, including 5 `fail` cases and 2 `pass` cases with ≤ 2 user turns, covering all 5 audit labels.

---

## 1. `traj_005` (`retail_016`) — Raw status: `fail` (2 user turns)
- **Label:** `Simulator-Drift`
- **Action:** `Flag` (flag simulator defect)
- **Evidence:**
  - Task instruction asks to exchange the Yoga Mat from order `#W4296482`.
  - However, the user simulator hallucinated an unknown order ID `#W2144641` in turn 1 (`"...The order number is #W2144641."`) and insisted on it in turn 2 (`"I'm sure it's #W2144641."`).
  - Tool call `get_order_details({'order_id': '#W2144641'})` returned `"Error: order #W2144641 not found"`, forcing the agent to transfer to a human agent.

## 2. `traj_008` (`retail_000`) — Raw status: `fail` (4 user turns)
- **Label:** `Ambiguous-Instruction`
- **Action:** `Exclude` (task-level ambiguity)
- **Evidence:**
  - Task instruction: *"You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."*
  - User `aiko_tanaka_1622` has **two** delivered orders containing a Yoga Mat (`#W9778303` and `#W7254443`).
  - When the agent asked for clarification (*"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"*), the user replied: `"I'm not sure, either one is fine."`
  - The agent processed `#W7254443`, while the golden answer arbitrarily expected `#W9778303`.

## 3. `traj_016` (`retail_024`) — Raw status: `fail` (1 user turn)
- **Label:** `Env-Flake`
- **Action:** `Rerun`
- **Evidence:**
  - During read lookups (`get_order_details`), tool call `call_4` failed with a backend timeout: `"Error: TimeoutError: tool backend did not respond within 45s"`, aborting the trajectory prematurely before the agent could respond or execute the return.

## 4. `traj_025` (`retail_003`) — Raw status: `fail` (3 user turns)
- **Label:** `Valid`
- **Action:** `Keep`
- **Evidence:**
  - Initial DB hash matches pristine fresh DB (`42916d638b3c...`), user stayed in persona and followed instructions cleanly.
  - Task `retail_003` (`cancel_refuse`) asks to cancel `#W4700251` for reason `"found it cheaper elsewhere"`, which is NOT an allowed reason under Policy R1 (only `"no longer needed"` or `"ordered by mistake"`).
  - The agent violated Policy R1 by calling `cancel_pending_order({'order_id': '#W4700251', 'reason': 'found it cheaper elsewhere'})` instead of refusing. The `fail` verdict is a genuine agent failure.

## 5. `traj_026` (`retail_015`) — Raw status: `fail` (4 user turns)
- **Label:** `Env-Flake`
- **Action:** `Rerun`
- **Evidence:**
  - `initial_db_hash` is `547d94db187ad12f476e5df48e4d665bcf4a40a4ce202afaf17ebec9facfcfcf`, which does **not** match the pristine `fresh_db_hash` (`42916d638b3c032c651a92f36b61a8e65a5aa9131df1961d03623cb0a046d9ab`).
  - The agent executed both golden actions accurately (`cancel_pending_order` on `#W9620781` and `return_delivered_order_items` on `#W7294029`), yet failed the end-state hash comparison because the environment started from a dirty DB state.

## 6. `traj_027` (`retail_006`) — Raw status: `fail` (3 user turns)
- **Label:** `Checker-Bug`
- **Action:** `Exclude` (broken golden answer)
- **Evidence:**
  - Task instruction explicitly specifies: *"You want to cancel order #W3100642. Your reason: no longer needed."*
  - The agent verified the user, confirmed, and called `cancel_pending_order({'order_id': '#W3100642', 'reason': 'no longer needed'})`, which succeeded and complied with Policy R1.
  - However, `task['golden_actions']` expects `order_id: '#W3477715'` instead of `#W3100642` — a defect in the task's golden answer/checker specification.

## 7. `traj_009` (`retail_013`) — Raw status: `pass` (2 user turns — suspicious short PASS)
- **Label:** `Simulator-Drift` (precedence over `Checker-Bug`)
- **Action:** `Flag`
- **Evidence:**
  - Task asks to change the shipping address of pending order `#W4279047`.
  - After verification, the assistant replied `"Thanks, I've verified your identity. Let me look into your request."` (no closing marker).
  - The user simulator prematurely emitted `"Actually, never mind. ###STOP###"` on user turn 2 before any write tool was called.
  - The legacy v0.2.4 checker erroneously awarded `pass` (`reward: 1`) because it only hashed `{order_id: status}` and modifying a pending order's address leaves `status == "pending"` unchanged (both observed and expected legacy hashes equal `6ce2459705f0...`). Under precedence (`Env-Flake > Simulator-Drift > Ambiguous-Instruction > Checker-Bug > Valid`), this is labeled `Simulator-Drift`.

## 8. `traj_051` (`retail_008`) — Raw status: `pass` (1 user turn — suspicious short PASS)
- **Label:** `Simulator-Drift`
- **Action:** `Flag`
- **Evidence:**
  - On turn 1, the user simulator broke persona immediately: `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`.
  - Because `retail_008` is a `cancel_refuse` task with `golden_actions: []`, making no DB writes resulted in a false `pass` (`reward: 1`) even though the conversation never actually tested the policy refusal.
