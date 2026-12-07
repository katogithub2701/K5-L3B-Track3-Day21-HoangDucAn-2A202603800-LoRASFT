# LAB 21 · Báo cáo (1 trang)

Nhóm: Hoàng Đức An (2A202603800 · cá nhân) · Máy: Colab T4 · Adapter: live do cá nhân train (`n21-lora`)
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: [Link](https://github.com/katogithub2701/K5-L3B-Track3-Day21-HoangDucAn-2A202603800-LoRASFT) · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [Link](https://drive.google.com/drive/folders/1S26R-i1UMjuiz1Wq0oNI8Hsk6_WLtsfh?usp=sharing) · Công cụ AI đã dùng: Antigravity (hỗ trợ kiểm tra codebase và hoàn thiện báo cáo)

## 1 · Mask audit
Ở bước mask audit trên mẫu `A-0002` (decision 3/4), chỉ phần quyết định cuối cùng của model (`<tool_call>...</tool_call><|im_end|>`, gồm 37 / 1194 token) được tính loss. Toàn bộ system prompt, các lượt gọi tool trước đó và các `<tool_response>` đều bị loại khỏi loss vì tool result là dữ liệu từ môi trường bên ngoài chứ không phải lời của model, đồng thời đảm bảo prompt lúc inference là prefix của text lúc train.

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0` · rows: `1040` · thời gian: 11.5 phút.

Training loss giảm chỉ phản ánh model khớp tốt hơn với phân phối token của tập train chứ chưa chứng minh model gọi đúng tool trên tập dev, nên không dùng loss để kết luận chất lượng mà phải đánh giá trực tiếp ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 60 tasks)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | `few` | 0.25 | 14207 |
| adapted | `zero` | 0.97 (0.9667) | 3449 |
| regression: contract còn lại (`sql`, `few`) | base → adapted | 0.1667 → 0.2667 | |

Kết luận: Adapter sau khi train thắng áp đảo baseline mạnh nhất của base (`few`: 0.25 → 0.97 `pass^k`, đồng thời giảm mạnh tokens/solved từ 14207 xuống 3449) trên contract `tool`, và không gây regression trên contract `sql` (thậm chí tăng nhẹ từ 0.1667 lên 0.2667, delta +0.10, format rate tăng từ 0.67 lên 0.94).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF · 60 tasks) | — | 0.97 (0.9667) |
| `n21-f16.gguf` (30 tasks) | 1198.2 | 0.97 (0.9667) |
| `n21-Q8_0.gguf` (30 tasks) | 639.4 | 0.97 (0.9667) |
| `n21-Q4_K_M.gguf` (30 tasks) | 396.7 | 0.97 (0.9667) |

Export sang GGUF (cả `f16`, `Q8_0` và `Q4_K_M`) không làm mất điểm `pass^k` (giữ nguyên 0.9667 trên 30 dev tasks, `format = 1.0`, `pass^1` giảm rất nhẹ từ 0.9778 xuống 0.9667). Trong `results/export.json` xác nhận `template_in_gguf = true` và `template_kwargs_sent = true`.

## 5 · Điều chúng tôi chưa chắc
Phép đo mới thực hiện với `k = 3`, `temperature = 0.7`, trên 60 dev tasks cho bước 3 và 30 dev tasks cho bước 4 (GGUF), chạy với một seed/lần train duy nhất nên có thể chưa phản ánh hết phương sai trên các tập dữ liệu lớn hơn hoặc các kịch bản ngoài phân phối LogiX. Ngoài ra, file adapter và GGUF hiện chưa nằm trong repo (đã `.gitignore`) nên cần kiểm tra lại link lưu trữ ngoài trước khi nộp.
