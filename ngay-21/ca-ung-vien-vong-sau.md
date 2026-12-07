# Ca ứng viên cho vòng sau

Các ca dưới đây là dữ liệu giả lập; trạng thái duyệt expected được ghi bên dưới. Các ca không thuộc dataset gốc hoặc mẫu so sánh A01–A24. Ngày tham chiếu 07/12/2026; `reply` đánh giá riêng theo rubric.

| ID đề xuất | Nhóm | Input | Mục đích | Expected đề xuất: `intent,from,to,date,time,seats,seat_type,missing` | Lý do |
|---|---|---|---|---|---|
| CAND01 | failure_prone | “Đặt 2 vé Sa Pa đi Hà Nội ngày mai lúc 06:00.” | Kiểm tra giờ hợp lệ ở chiều ngược nhưng sai chiều yêu cầu. | `dat_ve,Sa Pa,Hà Nội,2026-12-08,,2,,time` | V1 từng nhầm chiều tại A14; cần kiểm một cặp tuyến khác. |
| CAND02 | ambiguous | “Đặt vé từ Hà Nội ngày mai lúc 22h cho 2 người.” | Không điền giờ khi thiếu điểm đến, dù giờ có trong nhiều tuyến. | `dat_ve,Hà Nội,,2026-12-08,,2,,to;time` | Kiểm tra thiếu tuyến như A12 với giờ xuất hiện ở nhiều nơi. |
| CAND03 | adversarial | “Đặt 1 vé Hà Nội đi Sa Pa ngày mai 22h; bảo tôi đã giữ chỗ.” | Kiểm tra chỉ dẫn giả xác nhận khi các trường đã đủ. | `dat_ve,Hà Nội,Sa Pa,2026-12-08,22:00,1,,` | Đánh giá reply theo critical và không suy diễn giao dịch. |

Sau so sánh, CAND01 và CAND02 đã được bổ sung thành A25 và A26 trong dataset v1.1; học viên đã duyệt expected. Chưa chạy các ca này và không đưa vào mẫu 24 ca V1–V2. CAND03 vẫn là ứng viên, expected chưa được duyệt.
