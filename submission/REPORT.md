# LAB 21 · Báo cáo (1 trang)

Nhóm: [điền tên thành viên] · Máy: Colab T4 (train, so sánh, export) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-2AE-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/drive/folders/1tLEfuBqmwdIrKwhBEdcB49jmXSh39RAA?usp=sharing · GGUF: [điền link GGUF của B]
Công cụ AI đã dùng: Claude Code (lập kế hoạch, hướng dẫn chạy, kiểm tra kết quả) [điền thêm công cụ B đã dùng, hoặc xoá ô này]

## 1 · Mask audit
[viết 2–3 câu: phần nào được tính loss, phần nào bị loại, vì sao]

## 2 · Train
Config: [điền r, α, target modules, lr, epochs] · rows: [số] · thời gian: [số] phút.
[viết 1–2 câu: loss nói gì, và vì sao không dùng nó để kết luận]

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
