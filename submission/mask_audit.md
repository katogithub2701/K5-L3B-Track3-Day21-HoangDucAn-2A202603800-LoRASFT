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
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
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

Trong mẫu `A-0002` (decision 3/4), chỉ có phần quyết định cuối của model (`<tool_call>...</tool_call><|im_end|>`, chiếm 37 / 1194 token) được tính loss, còn toàn bộ system prompt, lịch sử hội thoại trước đó và các `<tool_response>` đều bị loại khỏi loss. Tool result không được tính loss vì đây là phản hồi từ môi trường bên ngoài ("lời của thế giới"), không phải đầu ra mà model cần học để tự sinh. Nếu dùng mode `everything` (tính loss trên toàn bộ 1194 token), model sẽ học thuộc cả system prompt và tool result giả lập, gây nhiễu gradient và dễ làm sai lệch hành vi gọi tool. Kết quả kiểm tra cũng xác nhận `Tool result có bị tính loss không = False` và `Prompt lúc inference là prefix của text training = True` ở lượt cuối, đảm bảo nhất quán giữa lúc train và inference.
