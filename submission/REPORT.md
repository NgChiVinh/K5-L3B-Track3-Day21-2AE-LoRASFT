# LAB 21 · Báo cáo (1 trang)

Nhóm: [điền tên thành viên] · Máy: Colab T4 (train, so sánh, export) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-2AE-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/drive/folders/1tLEfuBqmwdIrKwhBEdcB49jmXSh39RAA?usp=sharing · GGUF: [điền link GGUF của B]
Công cụ AI đã dùng: Claude Code (lập kế hoạch, hướng dẫn chạy, kiểm tra kết quả) [điền thêm công cụ B đã dùng, hoặc xoá ô này]

## 1 · Mask audit
[viết 2–3 câu: phần nào được tính loss, phần nào bị loại, vì sao]

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch (effective batch 8, 130 step, seed 21, fp16 trên T4) · rows: 1040 (3.1% token được tính loss; pool 1058 → 782 PASS → 727 sau khử trùng) · thời gian: 11.0 phút.
Split theo `task_id`: 360 task train / 60 task dev mỗi contract, task dev không vào train. Loss: 0.6453 (step 5) → 0.004 (step 130), xem `results/train_meta.json`.
[viết 1–2 câu: loss nói gì, và vì sao không dùng nó để kết luận]

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev tool + 60 task dev SQL, mọi run nhãn `live` (adapter do nhóm train). Base được thử zero (pass^k 0.07) và few (0.25), giữ few.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.93 | 3481 |
| regression: contract còn lại (sql, cùng prompt few) | base → adapted | 0.17 → 0.18 | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
