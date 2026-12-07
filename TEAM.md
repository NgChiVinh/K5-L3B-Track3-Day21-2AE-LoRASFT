# LAB 21 · Nhóm

Tên nhóm: 2AE · Lớp: L3B · Repo: K5-L3B-Track3-Day21-2AE-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Ngô Chí Vĩnh (trưởng nhóm) | 2A202603724 | Train adapter (CP2), so sánh base vs adapted (CP3) | [có / chưa] |
| 2 | Phạm Lê Chuẩn | 2A202603784 | Mask audit (CP1), export GGUF (CP4) | [có / chưa] |

# Cá nhân

## NgoChiVinh-2A202603724

- Checkpoint đã làm: CP2, CP3
- Đã làm gì: Chạy smoke train rồi train adapter LoRA trên Colab T4 (r=16, α=32, all-linear, 1040 dòng, 11 phút), sau đó lưu adapter lên Google Drive và bàn giao cho Chuẩn để export. Chạy bước 3 so sánh base (zero, few) với adapted trên cùng 60 task dev, k = 3; khi bị hết bộ nhớ GPU thì chạy lại cả 5 run với `--batch 8`. Đưa `results/` lên repo, kiểm tra bằng `verify.py`, và viết REPORT §2, §3, §5.
- Đóng góp: 50%

## PhamLeChuan-2A202603784

- Checkpoint đã làm: CP1, CP4
- Đã làm gì: Chạy CP1 mask audit, kiểm tra phần được tính và bị loại khỏi loss, đặc biệt là tool result. Chạy CP4 để xuất adapter sang GGUF ở các định dạng `f16`, `Q8_0`, `Q4_K_M` và đánh giá trên tập dev bằng `llama.cpp` (`results/export.json`). Tải các file GGUF lên Google Drive và bổ sung kết quả vào báo cáo.
- Đóng góp: 50%
