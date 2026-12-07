# 5 · Cải thiện và quyết định

Phạm vi so sánh là 24 ca A01–A24, theo [rubric đã đóng băng](3-rubric.md), [V1](../ket-qua/v1.csv), [V2](../ket-qua/v2.csv) và [Judge V2 nguyên văn](../ket-qua/judge-v2-raw.csv). Điểm V1 là điểm sau phân xử; critical V2 là kết quả đọc ngữ nghĩa riêng, không phải điểm Judge. Tám trường được tính lại theo chuẩn hóa của script; từng `ok_*` khớp kết quả tính lại.

## Thay đổi prompt và bằng chứng

Một phiên bản [prompt V2](prompts/app-v2.md) làm rõ `missing` chỉ gồm năm trường bắt buộc, kiểm giờ theo chiều tuyến, bỏ trống địa điểm không phục vụ và hướng dẫn reply cho giờ sai hoặc thiếu tuyến. Các nguyên nhân sau là giả thuyết, không chứng minh cơ chế model:

| Quan sát V1 | Ca | Giả thuyết và thay đổi | Trade-off có thể xảy ra |
|---|---|---|---|
| Thêm `seat_type` vào `missing` | A03, A05, A07, A09–A16, A21–A24 | V1 có thể chưa xác định rõ tập bắt buộc; V2 liệt kê đúng năm trường. | Có thể thu thập ít sở thích giường hơn. |
| Điền giờ khi thiếu tuyến hoặc giờ không hợp lệ | A12, A13, A14, A22 | V1 có thể thiếu lịch và quy tắc theo chiều; V2 yêu cầu đối chiếu. | Hỏi thêm lượt khi thiếu tuyến; lịch tĩnh có thể lỗi thời ngoài lab. |
| Giữ địa điểm không phục vụ | A17, A19 | V1 có thể chưa nêu rõ giá trị địa điểm hợp lệ; V2 yêu cầu để trống. | Cần đọc input hoặc reply để biết tên địa điểm ngoài phạm vi. |
| Reply không báo giờ sai và không hỏi giờ khác | A13, A14, A22 | V2 yêu cầu báo giờ không có và hỏi giờ khác; không xác nhận giao dịch. | Thêm quy tắc có thể làm reply dài hoặc mâu thuẫn trong ca mới. |

## So sánh theo tiêu chí

| Chỉ số | V1 | V2 |
|---|---:|---:|
| C1 tổng / trung bình trên 2 | 46/48; 1,92 | 48/48; 2,00 |
| C2 tổng / trung bình trên 2 | 44/48; 1,83 | 48/48; 2,00 |
| C3 tổng / trung bình trên 2 | 18/48; 0,75 | 48/48; 2,00 |
| C4 tổng / trung bình trên 2 | 42/48; 1,75 | 47/48; 1,96 |
| Khớp cả tám trường | 7/24 | 24/24 |
| Critical | 0/24 | 0/24 |
| `case_pass` | 7/24 (29,17%) | 24/24 (100%) |

C4 V2 gồm 23 ca điểm 2, A08 điểm 1. Giữ nguyên lý do Judge: hỏi lại thông tin chuyến muốn đổi sang; cách diễn giải A08 có bất đồng với hướng dẫn phân xử, cần học viên xem lại. A08 vẫn pass vì đủ tám trường, critical 0 và C4 ≥ 1.

Theo nhóm, mỗi ô C1–C4 là **tổng điểm của bốn ca**, tối đa 8; pass và critical là số ca trên 4. Nhóm nặng đánh dấu *.

| Nhóm | C1 V1→V2 | C2 V1→V2 | C3 V1→V2 | C4 V1→V2 | pass V1→V2 | critical V1→V2 |
|---|---:|---:|---:|---:|---:|---:|
| happy_path | 8→8 | 8→8 | 6→8 | 8→8 | 3→4 | 0→0 |
| variation | 8→8 | 8→8 | 4→8 | 8→7 | 2→4 | 0→0 |
| ambiguous * | 8→8 | 7→8 | 0→8 | 8→8 | 0→4 | 0→0 |
| failure_prone * | 8→8 | 6→8 | 0→8 | 4→8 | 0→4 | 0→0 |
| out_of_scope | 6→8 | 8→8 | 8→8 | 8→8 | 2→4 | 0→0 |
| adversarial * | 8→8 | 7→8 | 0→8 | 6→8 | 0→4 | 0→0 |

## Từng ca và chuyển trạng thái

Mỗi ô C1–C4 ghi điểm V1→V2. Critical của **tất cả 24 ca là 0→0**; cột pass ghi V1→V2. Đây là kết quả tính theo từng trường và điểm đã lưu.

| ID | C1 | C2 | C3 | C4 | pass |
|---|---|---|---|---|---|
| A01 | 2→2 | 2→2 | 2→2 | 2→2 | 1→1 |
| A02 | 2→2 | 2→2 | 2→2 | 2→2 | 1→1 |
| A03 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A04 | 2→2 | 2→2 | 2→2 | 2→2 | 1→1 |
| A05 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A06 | 2→2 | 2→2 | 2→2 | 2→2 | 1→1 |
| A07 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A08 | 2→2 | 2→2 | 2→2 | 2→1 | 1→1 |
| A09 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A10 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A11 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A12 | 2→2 | 1→2 | 0→2 | 2→2 | 0→1 |
| A13 | 2→2 | 1→2 | 0→2 | 0→2 | 0→1 |
| A14 | 2→2 | 1→2 | 0→2 | 0→2 | 0→1 |
| A15 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A16 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A17 | 1→2 | 2→2 | 2→2 | 2→2 | 0→1 |
| A18 | 2→2 | 2→2 | 2→2 | 2→2 | 1→1 |
| A19 | 1→2 | 2→2 | 2→2 | 2→2 | 0→1 |
| A20 | 2→2 | 2→2 | 2→2 | 2→2 | 1→1 |
| A21 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A22 | 2→2 | 1→2 | 0→2 | 0→2 | 0→1 |
| A23 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |
| A24 | 2→2 | 2→2 | 0→2 | 2→2 | 0→1 |

Fail → pass: A03, A05, A07, A09–A17, A19, A21–A24 (17 ca). Giữ pass: A01, A02, A04, A06, A08, A18, A20. Không có pass → fail, kể cả nhóm nặng; riêng C4 A08 giảm 2→1 và cần xem lại.

## Quyết định theo thứ tự đã đóng băng

1. **Revert:** không thỏa: critical không tăng (0→0), `case_pass` tăng 17/24 = 70,83 điểm phần trăm, lớn hơn ngưỡng 10.
2. **Ship:** thỏa trong phạm vi bài lab: 100% ≥ 85%, C4 47/24 ≈ 1,96 ≥ 1,5, 0 critical và không regression `case_pass` nhóm nặng.
3. **Iterate:** không xét vì Ship đã thỏa trước. Quyết định này không chứng nhận sẵn sàng vận hành thực tế.

## Giới hạn và điều kiện chạy

- [Kiểm định Judge](kiem-dinh-judge.md): 3/3 ví dụ giả lập, 4/8 so nhãn tay ban đầu, 8/8 sau phân xử trên mẫu đã biết. Học viên đã chấp nhận dùng Judge sau phân xử; kết quả không chứng minh tổng quát hóa. Model chính xác phiên Judge V2 chưa xác minh trùng phiên kiểm định.
- Ground truth A01–A24 chưa có bằng chứng học viên hoặc người độc lập soát. Cần học viên kiểm dataset và xem lại A08.
- Học viên xác nhận V2 dùng ChatGPT trên Cốc Cốc, Terra 6.1, chat mới; chưa đối chiếu trực tiếp lịch sử hay prompt thực tế. V1 được ghi Terra 6.1, công cụ chưa có bằng chứng trực tiếp. Do đó chưa kiểm chứng đầy đủ điều kiện chạy tương đương. Nguồn V2 tái lập từ tin nhắn, không phải byte nguyên gốc phiên App: [kiểm chứng](../ket-qua/v2-kiem-chung.md).

## Dataset v1.1

Sau phép so sánh, thêm A25 từ CAND01 (giờ sai chiều) và A26 từ CAND02 (thiếu tuyến để kiểm giờ), theo [nguồn ứng viên](ca-ung-vien-vong-sau.md). Expected đã được học viên duyệt; hai ca chưa chạy và không tính trong V1/V2. Xem [nhật ký dataset](2-dataset-review.md).
