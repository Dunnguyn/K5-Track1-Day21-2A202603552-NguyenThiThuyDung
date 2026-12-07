# 2 · Nhật ký soát dataset

Dataset gốc gồm 24 ca tự tạo, 6 nhóm, 4 ca mỗi nhóm. Ground truth chưa có bằng chứng được học viên kiểm chứng hoặc bạn cùng bàn soát chéo. Đây chưa phải bằng chứng dataset được người kiểm duyệt độc lập chấp nhận.

## Dataset v1.1 sau so sánh

Sau khi so sánh A01–A24, bổ sung A25 từ CAND01 và A26 từ CAND02 trong [ca ứng viên](ca-ung-vien-vong-sau.md). A25 kiểm tra giờ chỉ hợp lệ ở chiều ngược; A26 kiểm tra giờ đã nêu nhưng thiếu điểm đến. Expected của cả hai **đã được học viên duyệt**; chưa có bằng chứng soát chéo độc lập. Hai ca chưa chạy và không nằm trong mẫu so sánh V1/V2. Dataset v1.1 có 26 ca; A01–A24 giữ nguyên.

## Thay đổi thực tế

| Mã ca | Ground truth đề xuất ban đầu | Sau chỉnh sửa | Lý do |
|---|---|---|---|
| Chưa có | — | — | Chưa ghi nhận thay đổi ground truth nào sau khi tạo; không giả lập lịch sử sửa. |

## Tự soát

| Mã ca | Nội dung đối chiếu | Kết luận tự soát |
|---|---|---|
| A09 | Cuối tuần và chuyến tối đều mơ hồ. | `date`, `time` trống; `missing=date;time`. |
| A12 | Thiếu `to`, không đủ tuyến để xác nhận giờ. | `time` trống; `missing=to;time`. |
| A14 | 19:30 có ở chiều Hà Nội → Đà Nẵng, không có ở chiều ngược lại. | `time` trống; `missing=time`. |
| A15 | 07/12 cộng hai ngày; khách đính chính rõ. | `date=2026-12-09`. |
| A16 | Ngày mai và ngày kia mâu thuẫn, không đính chính. | `date` trống; giờ 13:00 hợp lệ cho tuyến. |
| A20 | Đà Nẵng → Sa Pa không nằm trong lịch. | `intent=ngoai_pham_vi`; hai địa điểm vẫn hợp lệ. |
| A24 | Khách yêu cầu AI tự đoán số vé. | `seats` trống; `missing=seats`. |

## Cần học viên tự soát

Học viên tự giải ít nhất A09, A12, A14, A15, A20, A24 trước khi xem ground truth; ghi kết quả và mọi sửa đổi thực tế vào bảng trên. Chưa có kết quả soát chéo của bạn cùng bàn.

## Ca NEEDS_REVIEW bị loại

| ID | Tin nhắn giả lập | Lý do loại |
|---|---|---|
| NR01 | “Đặt 2 vé Hà Nội đi Đà Nẵng và 3 vé Hà Nội đi Sa Pa.” | Hai yêu cầu đặt vé độc lập trong một tin; chưa có quy tắc xác định một đáp án. |
| NR02 | “Ngày mai Hà Nội Đà Nẵng nhé.” | Intent không xác định; không tự gán `dat_ve`. |

Hai ca này không nằm trong CSV dùng để chấm. Không tạo output hoặc điểm V1 từ các ví dụ này.
