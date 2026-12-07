# LAB 21 · Báo cáo (1 trang)

Nhóm: 2AE · Ngô Chí Vĩnh (2A202603724), Phạm Lê Chuẩn (2A202603784) · Máy: Colab T4 (train, so sánh, export) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-2AE-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/drive/folders/1tLEfuBqmwdIrKwhBEdcB49jmXSh39RAA?usp=sharing · GGUF (f16, Q8_0, Q4_K_M): https://drive.google.com/drive/folders/1K1VztujUvCazpbNzN5pLenfzrpTJCfjD
Công cụ AI đã dùng: Claude Code (lập kế hoạch, hướng dẫn chạy, kiểm tra kết quả); Codex (rà soát mask audit và hỗ trợ soạn báo cáo).

## 1 · Mask audit
Ở mode mặc định, loss chỉ tính trên quyết định gọi tool cuối của assistant: 37/1194 token (3.1%); system prompt, user prompt, các lượt trước và tool result đều bị mask. Tool result là phản hồi từ môi trường, không phải nội dung model cần tự sinh; nếu dùng `--mode everything`, cả 1194 token, kể cả tool result, sẽ bị tính loss. Khi render nguyên trajectory, chỉ 1/4 lượt có prefix khớp vì template Qwen3 thêm khối `<think></think>` rỗng ở lượt assistant cuối; pipeline tách mỗi quyết định thành một dòng train để quyết định cần học luôn là lượt cuối và có prefix đúng.

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch (effective batch 8, 130 step, seed 21, fp16 trên T4) · rows: 1040 (3.1% token được tính loss; pool 1058 → 782 PASS → 727 sau khử trùng) · thời gian: 11.0 phút.
Split theo `task_id`: 360 task train / 60 task dev mỗi contract, task dev không vào train. Loss: 0.6453 (step 5) → 0.004 (step 130), xem `results/train_meta.json`.
Loss giảm từ 0.6453 xuống 0.004 sau 130 step, nghĩa là model đã chép lại gần như hoàn hảo 34.400 token quyết định (3.1% số token) trong chính dữ liệu train. Con số đó không cho biết model có gọi đúng tool và đúng luật trên task chưa từng thấy hay không; loss gần 0 còn có thể là dấu hiệu học thuộc. Vì vậy nhóm không chọn hay đánh giá adapter theo loss, mà dùng pass^k trên 60 task dev ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev tool + 60 task dev SQL, mọi run nhãn `live` (adapter do nhóm train). Base được thử zero (pass^k 0.07) và few (0.25), giữ few.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.93 | 3481 |
| regression: contract còn lại (sql, cùng prompt few) | base → adapted | 0.17 → 0.18 | |

Kết luận: **Có, trên contract tool.** Trên cùng 60 task dev và k = 3, adapted với prompt zero đạt pass^k 0.93, so với 0.25 của base dùng prompt tốt nhất (few-shot; base zero-shot chỉ đạt 0.07). Adapted còn rẻ hơn khoảng 4 lần: 3481 so với 14207 token cho mỗi task giải được, vì prompt không cần 4 ví dụ (1054 so với 1917 token prompt mỗi call) và có ít lượt hỏng hơn.
Đổi lại, nhóm phải train 11 phút trên T4, rồi quản lý và export thêm một adapter. Trên contract SQL (không được train, cùng prompt few-shot), pass^k đi từ 0.17 lên 0.18, tức chênh 1 task trên 60. Mức này nằm trong độ nhiễu, nên nhóm chỉ kết luận là **không thấy regression**, chứ không nói SQL tốt lên. Riêng tỉ lệ câu trả lời SQL đúng định dạng tăng từ 0.67 lên 0.85, nhóm chưa giải thích được nguyên nhân.
Task dev cùng dạng với task train (chỉ tách theo `task_id`), nên mức thắng này chỉ áp dụng cho đúng loại yêu cầu vận hành này.

## 4 · Export
Chạy lại trên 30 task dev tool đầu tiên (`--limit 30`, k = 3), cùng task IDs với điểm trước export (`results/export.json`).

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.87 |

F16 và Q8_0 đều đạt pass^k 1.00 so với 0.97 trước export; chênh lệch này chỉ tương đương khoảng một task trên 30 và nằm trong nhiễu mẫu. Q4_K_M đạt 0.87 (giảm khoảng 3 task trên 30), còn chat template được đóng gói trong GGUF (`template_in_gguf: true`).

## 5 · Điều chúng tôi chưa chắc
- **Mẫu nhỏ:** mỗi contract chỉ có 60 task dev, k = 3. Một task chênh lệch đã là 0.0167 pass^k, nên những khác biệt cỡ vài task (như regression SQL 0.17 → 0.18) không phân biệt được với nhiễu.
- **Một lần train, một seed:** chỉ train một adapter (seed 21) và chạy bước 3 một lần với sampling temperature 0.7. Nhóm chưa đo độ dao động giữa các seed hay giữa các lần chạy, nên không có khoảng tin cậy cho 0.93 và 0.25.
- **Dev cùng phân phối với train:** dev được tách theo `task_id` (0 task trùng), nhưng vẫn cùng loại yêu cầu, cùng 6 tool, cùng 5 luật, cùng database. Kết quả không nói được gì về yêu cầu kiểu mới, tool mới hay luật mới.
- **Dữ liệu train chỉ tốt bằng checker:** adapter được train trên các trajectory checker v3 cho PASS. Nếu checker còn lỗ hổng thì lỗi đó cũng được học, và cũng có thể được chấm PASS ở dev. Nhóm chưa tự đọc bằng mắt các dòng PASS để kiểm tra.
- **Thay đổi so với mặc định:** bước 3 chạy với `--batch 8` thay vì 16, vì lượt base few-shot làm T4 hết bộ nhớ. Batch chỉ đổi số chuỗi sinh song song; task, k, prompt và cách chấm giữ nguyên. Toàn bộ 5 run được chạy lại trong cùng một lệnh sau khi đổi batch.
- **Máy:** train, so sánh và export đều chạy trên Colab T4 (fp16). Nhóm chưa kiểm tra kết quả có giữ nguyên trên GPU khác (bf16) hay không.
