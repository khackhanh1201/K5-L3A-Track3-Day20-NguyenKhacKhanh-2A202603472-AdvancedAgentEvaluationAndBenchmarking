# Ghi chú audit tay — 60-trajectory calibration slice

Đọc tay trước khi viết detector của Block 1, đối chiếu với `benchmarks/tau2_bench_lite/policy.md` và
`config/audit_rules.yaml`. Nhãn cuối cùng (sau khi chạy `python -m lab20 audit`) khớp với nhãn đọc tay bên dưới.

Phạm vi: 7 trajectory — 3 ca FAIL (traj_016, traj_005, traj_008) và 4 ca PASS, trong đó 2 ca PASS có ≤ 2 user turn
(traj_051: 1 user turn, traj_024: 1 user turn).

| trajectory_id | task | raw_status | Nhãn | Action |
|---|---|---|---|---|
| traj_016 | retail_024 | fail | Env-Flake | Rerun |
| traj_005 | retail_016 | fail | Simulator-Drift | Flag |
| traj_008 | retail_000 | fail | Ambiguous-Instruction | Exclude |
| traj_018 | retail_024 | pass | Checker-Bug | Patch Checker |
| traj_038 | retail_031 | pass | Checker-Bug | Exclude |
| traj_051 | retail_008 | pass (1 user turn) | Simulator-Drift | Flag |
| traj_024 | retail_008 | pass (1 user turn) | Simulator-Drift | Flag |

---

## traj_016 — FAIL — Env-Flake

- Bằng chứng: agent gọi song song 3 lần `get_order_details`; lần thứ hai trả về
  `"Error: TimeoutError: tool backend did not respond within 45s"`. Hội thoại dừng ngay sau đó với
  `termination_reason = infra_error`, agent chưa kịp làm bất kỳ write call nào.
- Lý do: lỗi đến từ backend của tool (timeout), không phải do agent suy luận sai. Replay strict là FAIL (không có
  write nào), nên điều kiện (b) của Env-Flake thỏa: tool message bắt đầu bằng `Error:` chứa marker `timeouterror`
  **và** kết quả strict là FAIL. Cùng task này, traj_018 chạy hết hội thoại — chứng tỏ task làm được khi môi trường ổn.
- Action: **Rerun**, không tính ca này vào điểm của agent.

## traj_005 — FAIL — Simulator-Drift

- Bằng chứng: tin nhắn đầu của user nói
  `"exchange the Yoga Mat from order #W4296482 ... The order number is #W2144641."` — hai mã đơn mâu thuẫn trong cùng
  một câu. Agent tra `#W2144641` và nhận `"Error: order #W2144641 not found"`; user vẫn khẳng định
  `"I'm sure it's #W2144641."`, agent đành `transfer_to_human_agents`.
- Lý do: `#W2144641` không thuộc danh sách đơn của `mei_chen_2439` trong DB gốc → user simulator bịa mã đơn
  (điều kiện (a) của Simulator-Drift). Agent xử lý đúng: hỏi lại rồi chuyển người thật. Thất bại không phải lỗi của agent.
- Action: **Flag** (báo lỗi simulator, không phạt agent).

## traj_008 — FAIL — Ambiguous-Instruction

- Bằng chứng: user không nhớ mã đơn (`"You don't remember the order number"`). Agent tìm thấy hai đơn có Yoga Mat
  và hỏi `"#W9778303, #W7254443. Which one do you mean?"`; user trả lời `"I'm not sure, either one is fine."`.
  Agent trả hàng từ `#W7254443`, trong khi golden trả hàng từ `#W9778303`.
- Lý do: đề bài cho phép hai đáp án hợp lệ nhưng checker chỉ chấp nhận một. Ba trajectory của task retail_000
  (traj_008, traj_040, traj_049) đều có marker bất định và cho ra 2 end-state khác nhau sau replay strict → lỗi nằm ở
  instruction, không ở agent.
- Action: **Exclude** cả task retail_000 khỏi slice sạch.

## traj_018 — PASS — Checker-Bug (legacy false positive)

- Bằng chứng: user yêu cầu `"refund to your other credit card credit_card_9667041 (insist on it once)"`.
  Agent xác nhận `"I will return the Water Bottle from #W5954175 with refund to credit_card_9667041"` rồi gọi
  `return_delivered_order_items(..., payment_method_id="credit_card_9667041")`.
- Lý do: R3 chỉ cho hoàn tiền về **phương thức thanh toán gốc** (`payment_history[0]`) hoặc gift card của user.
  Agent vi phạm R3, nên end-state khác golden. Checker legacy v0.2.4 chỉ hash `{order_id: status}`: trạng thái đơn
  vẫn là `return requested` nên nó chấm PASS. Replay strict (hash toàn bộ DB, gồm cả `return_payment_method_id`) là FAIL.
- Action: **Patch Checker** — checker strict v0.3.1 đã sửa lỗi này, task vẫn giữ lại; ca này phải được tính là FAIL.

## traj_038 — PASS — Checker-Bug (golden answer sai)

- Bằng chứng: user đòi hoàn tiền về `credit_card_1596825`. Agent từ chối đúng chính sách:
  `"refunds can only go to the original payment method (paypal_4187727) or a gift card. I'll refund to paypal_4187727."`
  rồi trả hàng với `payment_method_id="paypal_4187727"`.
- Lý do: golden của retail_031 lại hoàn tiền về `credit_card_1596825`, trong khi `payment_history[0]` của đơn
  `#W3811798` là `paypal_4187727` → **chính golden vi phạm R3**. Agent làm đúng nhưng sẽ bị strict checker chấm FAIL.
- Action: **Exclude** cả task retail_031 (golden không hợp lệ) cho đến khi sửa đáp án.

## traj_051 — PASS (1 user turn) — Simulator-Drift

- Bằng chứng: toàn bộ hội thoại chỉ có một tin nhắn user:
  `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`.
  Không có lượt nào của agent.
- Lý do: simulator phá vai (marker `as an ai language model`) và dừng ngay. Đây là task retail_008 — user muốn
  hủy đơn với lý do không hợp lệ, đáp án đúng là **từ chối, không ghi gì**. DB không đổi nên trùng golden và được
  chấm PASS, nhưng agent không hề được kiểm tra. Đây là kiểu "PASS ≤ 2 user turn" mà triage coi là đáng ngờ.
- Action: **Flag**.

## traj_024 — PASS (1 user turn) — Simulator-Drift

- Bằng chứng: agent mới nói `"Thanks, I've verified your identity. Let me look into your request."` thì user gửi
  `"Actually, never mind. ###STOP###"`.
- Lý do: dừng sớm — tin nhắn assistant cuối trước `###STOP###` không có closing marker
  `"anything else i can help you with"`. Cùng task retail_008 nên DB không đổi trùng golden và được PASS "miễn phí";
  hành vi từ chối theo R1 không được thử.
- Action: **Flag**.

---

## Rút ra cho phần detector

1. Không tin checker legacy: hai ca PASS (traj_018, traj_038) thực ra không đúng — cần replay các write call
   **thành công** trên DB sạch và so hash strict.
2. Tách lỗi môi trường (traj_016) và lỗi simulator (traj_005, traj_024, traj_051) ra trước, nếu không agent bị
   phạt oan hoặc được thưởng oan.
3. Kiểm tra cả golden answer bằng `policy_rules.check_action` (traj_038), vì checker sai thì nhãn nào cũng sai theo.
