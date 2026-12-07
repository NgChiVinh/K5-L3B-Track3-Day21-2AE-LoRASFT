# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
{"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở chế độ mặc định, loss chỉ được tính trên quyết định gọi tool cuối cùng của assistant (37 token trên tổng số 1194 token, chiếm khoảng 3.1%), còn phần system prompt, user prompt và tool result đều được mask (không tính loss). Tool result không mang loss vì đây là dữ liệu phản hồi từ hệ thống/môi trường bên ngoài, không phải nội dung do model tự sinh ra. Với cờ `--mode everything`, toàn bộ 1194 token đều bị tính loss, kể cả dữ liệu trả về từ tool; như vậy model có thể học thuộc dữ liệu này thay vì chỉ học cách ra quyết định. Kết quả 1/4 là khi render nguyên trajectory: template Qwen3 chỉ thêm khối `<think></think>` rỗng vào lượt assistant cuối, còn ba lượt trước không có khối này; khi inference, mỗi quyết định lại được tạo ở vị trí lượt cuối nên prefix của ba lượt giữa không khớp. Pipeline vì thế tách trajectory thành một dòng train cho mỗi quyết định, đưa quyết định cần học thành lượt cuối; kiểm tra prefix trên từng dòng cho kết quả đúng (như `True` ở quyết định này).
