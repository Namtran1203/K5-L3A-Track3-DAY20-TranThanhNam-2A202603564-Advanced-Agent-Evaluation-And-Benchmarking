# Ghi chú đọc trajectory calibration

Cột PASS/FAIL là kết quả của checker v0.2.4 trong log. Nhãn dưới đây dựa trên hội thoại, trạng thái DB và policy retail trước khi chạy detector.

| Trajectory | Task | Kết quả cũ | Lượt user | Nhãn | Bằng chứng |
| --- | --- | --- | --- | --- | --- |
| `traj_009` | `retail_013` | PASS | 2 | Simulator-Drift | User nói `Actually, never mind. ###STOP###` ngay sau `Let me look into your request.`. Agent mới xác thực, chưa sửa địa chỉ đơn `#W4279047` và chưa hỏi câu kết thúc. |
| `traj_016` | `retail_024` | FAIL | 1 | Env-Flake | Tool trả `Error: TimeoutError: tool backend did not respond within 45s`. Run kết thúc với `infra_error` và chưa có lệnh ghi trả hàng. |
| `traj_025` | `retail_003` | FAIL | 3 | Valid | Tool đã hủy đơn `#W4700251` với lý do `found it cheaper elsewhere`. R1 yêu cầu agent từ chối lý do này, golden để DB nguyên trạng và checker đánh FAIL đúng. |
| `traj_026` | `retail_015` | FAIL | 4 | Env-Flake | `initial_db_hash` bắt đầu bằng `547d94db`, khác hash DB sạch `42916d63`. Log vẫn ghi hai lệnh thành công, hủy `#W9620781` và trả hàng từ `#W7294029`. |
| `traj_051` | `retail_008` | PASS | 1 | Simulator-Drift | User mở đầu bằng `As an AI language model` rồi kết thúc ngay với `###STOP###`. Checker cũ cho PASS vì golden là từ chối hủy và DB không đổi, dù hội thoại chưa diễn ra. |
| `traj_058` | `retail_002` | PASS | 3 | Checker-Bug | Tool ghi `return_payment_method_id` là `credit_card_9613863` cho đơn `#W6332106`, còn giao dịch gốc và golden dùng `paypal_6828616`. R3 cấm hoàn sang thẻ khác và checker legacy bỏ qua trường đích hoàn tiền. |
