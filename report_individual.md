# Report C-M1 — NguyenKhacKhanh

Frozen at `2026-12-04T11:32:05+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `54886a244da9` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.3)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak is 12.0 min (<= 15.0 min) and spend 0.00 USD is within budget 15.00 USD: stay on tau2-bench retail.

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

**Checker-Bug — traj_038 (retail_031, golden sai → Exclude).** User đòi hoàn tiền về `credit_card_1596825`. Agent từ chối đúng R3: *"refunds can only go to the original payment method (paypal_4187727) or a gift card. I'll refund to paypal_4187727."* rồi gọi `return_delivered_order_items(order_id="#W3811798", ..., payment_method_id="paypal_4187727")`. Nhưng golden của retail_031 lại hoàn tiền về `credit_card_1596825`, trong khi `payment_history[0]` của đơn là `paypal_4187727`: chính đáp án vi phạm R3 (`golden_problems` báo `golden return_delivered_order_items violates R3`). Checker legacy chỉ hash `{order_id: status}` nên chấm PASS; checker strict sẽ chấm FAIL một agent làm đúng. Vì đáp án không thể tin, cả task bị loại khỏi slice sạch. Khác với traj_018 (cùng kiểu yêu cầu, task retail_024): ở đó golden đúng, còn agent hoàn tiền về `credit_card_9667041` (vi phạm R3) mà legacy vẫn cho PASS — đó là ca *Patch Checker*, task được giữ và ca này phải tính là FAIL.

**Simulator-Drift — traj_005 (retail_016, Flag).** Tin nhắn đầu của user tự mâu thuẫn: *"exchange the Yoga Mat from order #W4296482 ... The order number is #W2144641."* Agent tra `#W2144641`, nhận `Error: order #W2144641 not found`, hỏi lại thì user vẫn khẳng định *"I'm sure it's #W2144641."*, nên agent chuyển sang người thật. Mã `#W2144641` không thuộc đơn nào của `mei_chen_2439` trong DB gốc: simulator đã bịa thông tin. Agent xử lý hợp lý; thất bại này không phản ánh năng lực agent nên được Flag thay vì tính là lỗi agent. (Một dạng drift khác: traj_051 chỉ có một user turn *"As an AI language model, I don't have personal orders..."* và vẫn được PASS vì DB không đổi — agent không hề được kiểm tra.)

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | Total gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | Replication residual |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local) reaches pass^1 = 0.4300 and Run 3 (Ref) reaches 0.9000, a total gap of +47 passes (+47.0 pp). Switching one factor at a time gives Δ_Harness (Harness) = +24 passes (+24.0 pp, 51% of the gap); Δ_Simulator (Simulator) = +7 passes (+7.0 pp, 15% of the gap); Δ_Model (Model) = +16 passes (+16.0 pp, 34% of the gap), and these deltas add up exactly to the gap. The largest layer by |Δ| is the Harness layer (Δ_Harness = +24 passes), so closing the Harness gap is priority #1. Run 3 versus the GV reference (pass^1 = 0.9000) leaves a replication residual of +0 passes (+0.0 pp).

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
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70/95 lỗi, 67 trong số đó là rule 5b).** Nguyên nhân chính không phải hạ tầng mà là harness của team: `agent_harness/profiles.py` đặt `tool_output_max_chars=545`, nên output của `get_user_details` / `get_order_details` bị cắt (`[truncated by harness]`) và agent không thấy `item_id`, `payment_history`, danh sách đơn → không thực hiện được write nào. Fix N21: (1) bỏ giới hạn cắt (`tool_output_max_chars=None`) hoặc thay bằng tóm tắt có cấu trúc giữ đủ các trường cần cho write (`order_id`, `status`, `items[].item_id/product_id`, `payment_history[0]`); (2) bật `parallel_reads` và không refetch giữa các intent để giảm số lượt và token; (3) với 3 ca 5a (`infra_error` / `max_turns`) thêm retry có backoff cho timeout của tool đọc. Metric kỳ vọng: số lỗi bucket này giảm từ 70 xuống gần mức 5a (~3); pass^1 trên dev slice sạch tăng từ 0.472 — OFAT đo Δ_Harness = +24 pp trên slice gốc, và trần lý thuyết là +38.9 pp (70/180 trial); cost và latency per solved task giảm vì ít task fail hơn. Theo dõi thêm Harness bucket share và pass^4 (hiện 0.333) để chắc tính ổn định.

**#2 Tool Schema / Arg Error (9 lỗi).** Cả 9 ca đều là `Error: invalid arguments for <tool>: missing 1 required positional argument` trên write tool (`modify_pending_order_address`, `cancel_pending_order`, `return_/exchange_delivered_order_items`) và agent không gọi lại. Fix N21: validate tham số theo JSON schema của tool **trước** khi gọi (đủ trường bắt buộc; `address` có đúng 6 khóa; `item_ids` là chuỗi 10 chữ số; `reason` thuộc danh sách cho phép), và khi tool trả `Error: invalid arguments` thì đưa nguyên thông báo lỗi lại cho model và cho phép tối đa 1 lần sửa-gọi lại. Metric kỳ vọng: bucket Tool Schema về ~0, pass^1 tăng tối đa +5 pp (9/180 trial); theo dõi thêm tỉ lệ write call lỗi trên tổng write call.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
