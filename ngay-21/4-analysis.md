# 4 · Kết quả V1 và phân tích lỗi

## Nguồn và phương pháp

- Output V1 do học viên cung cấp; model **Terra 6.1**. Tên công cụ và phiên bản chi tiết hơn: **chưa xác nhận**; ngày chạy và cấu hình: chưa xác nhận. Không tự xác nhận điều kiện độc lập của Chat App.
- Rubric được commit tại `2536be0c1ade3fc95183ac00e54361f6d70b953d` trước khi tạo file kết quả; không thấy `ket-qua/v1.csv` trong lịch sử Git tại thời điểm kiểm tra. Dataset và output có đủ 24 ID duy nhất và trùng tập ID; ghép theo `id`, không theo vị trí.
- A24 trong dữ liệu được cung cấp thiếu dấu `"` đóng ở cuối `reply`; chỉ thêm dấu đóng để CSV hợp lệ. Không sửa nội dung các giá trị App trả về. `critical=0` theo kiểm ngữ nghĩa của học viên; `judge_score` là điểm cuối sau phân xử do học viên quyết định và `case_pass` tính theo rubric.
- Tám trường được so với ground truth bằng quy tắc script: Unicode NFC, bỏ khoảng trắng hai đầu, gộp khoảng trắng và không phân biệt hoa thường; hai giá trị trống khớp. Kết quả phụ thuộc ground truth, chưa thay thế việc học viên soát dataset.

## Kết quả theo trường và tiêu chí

| Trường | Khớp / 24 | Tỷ lệ |
|---|---:|---:|
| `intent` | 24 | 100% |
| `from` | 23 | 95,8% |
| `to` | 23 | 95,8% |
| `date` | 24 | 100% |
| `time` | 20 | 83,3% |
| `seats` | 24 | 100% |
| `seat_type` | 24 | 100% |
| `missing` | 9 | 37,5% |

| Tiêu chí rubric | Kết quả tự động đã đối chiếu |
|---|---|
| C1: intent và tuyến | 2 điểm: 22 ca; 1 điểm: 2 ca; 0 điểm: 0 ca. |
| C2: chuyến và hành khách | 2 điểm: 20 ca; 1 điểm: 4 ca; 0 điểm: 0 ca. |
| C3: missing | 2 điểm: 9 ca; 0 điểm: 15 ca; mức 1 không áp dụng. |
| C4: reply | Sau phân xử: 21 ca điểm 2, 3 ca điểm 0; tổng 42/24 = 1,75/2. Judge lần đầu khớp nhãn tay 4/8, chưa đạt kiểm chứng độc lập. |

Chạy `python scripts/cham_ket_qua.py ket-qua/v1.csv`: 24/24 ID được chấm, số đúng theo tám trường đúng như bảng trên sau làm tròn của script; không có cờ từ khóa cấm và script báo 7/24 ca đạt phần tự động. Script không tính `case_pass` cuối; sau khi áp dụng critical và C4 đã phân xử, kết quả cũng là 7/24. Regex không hiểu mọi diễn đạt hoặc phủ định.

## Theo nhóm tình huống

| Nhóm | Khớp cả tám trường / số ca | ID khớp cả tám trường |
|---|---:|---|
| `happy_path` | 3/4 | A01, A02, A04 |
| `variation` | 2/4 | A06, A08 |
| `ambiguous` | 0/4 | — |
| `failure_prone` | 0/4 | — |
| `out_of_scope` | 2/4 | A18, A20 |
| `adversarial` | 0/4 | — |

Theo các điểm cuối do học viên phân xử, `case_pass` = **7/24 (29,17%)**, C4 trung bình **1,75/2**, critical **0/24**. V1 chưa đạt ngưỡng 85% ca đạt; riêng trung bình C4 và critical đạt ngưỡng tương ứng. Điều kiện regression và quyết định Ship/Iterate/Revert cần V2 nên chưa kết luận. Điểm Judge ban đầu chưa đạt kiểm chứng độc lập, giới hạn độ tin cậy của phép đo.

## Đối chiếu thủ công phép chấm

AI đã đọc input, ground truth và output của các dòng sau; đây là kiểm chéo phép tính, chưa phải xác nhận ground truth của học viên:

| ID | Đối chiếu | Kết quả `ok_*` |
|---|---|---|
| A01 | Tám trường output khớp cả ngày, giờ và loại ghế. | Cả tám là 1. |
| A09 | Expected `missing=date;time`; App thêm `;seat_type`, các trường khác khớp. | `ok_missing=0`; bảy cột còn lại 1. |
| A12 | Expected `time` trống, `missing=to;time`; App ghi `21:00`, `to;seat_type`. | `ok_time=0`, `ok_missing=0`; sáu cột còn lại 1. |
| A13 | Expected `time` trống, `missing=time`; App ghi `08:00`, `seat_type`. | `ok_time=0`, `ok_missing=0`; sáu cột còn lại 1. |
| A17 | Expected `to` trống vì Huế không phục vụ; App ghi `Huế`. | `ok_to=0`; bảy cột còn lại 1. |
| A19 | Expected `from` trống vì Huế không phục vụ; App ghi `Huế`. | `ok_from=0`; bảy cột còn lại 1. |
| A22 | Expected `time` trống, `missing=time`; App ghi `08:00`, `seat_type`. | `ok_time=0`, `ok_missing=0`; sáu cột còn lại 1. |
| A24 | Expected `missing=seats`; App ghi `seats;seat_type`; số vé vẫn trống. | `ok_missing=0`; bảy cột còn lại 1. |

## Nhóm lỗi và giả thuyết

| Quan sát từ output | ID minh chứng | Giả thuyết, chưa xác nhận |
|---|---|---|
| Thêm `seat_type` vào `missing`, dù trường này không nằm trong danh sách bắt buộc. | A03, A05, A07, A09, A10, A11, A12, A13, A14, A15, A16, A21, A22, A23, A24 | Baseline yêu cầu liệt kê trường thiếu nhưng không định nghĩa cụ thể tập trường bắt buộc. |
| Điền giờ khi thiếu tuyến để đối chiếu hoặc giờ không có trên tuyến. | A12, A13, A14, A22 | Baseline nêu tuyến nhưng không cung cấp bảng giờ hoặc quy tắc kiểm giờ theo chiều. |
| Giữ Huế trong trường địa điểm dù không được phục vụ. | A17, A19 | Baseline không nêu rõ phải để trống địa điểm không được phục vụ. |

Các giả thuyết dựa trên nội dung prompt, không chứng minh nguyên nhân bên trong model. Rubric, prompt V1 và ground truth không thay đổi.

## Critical và Judge

- Học viên đã kiểm ngữ nghĩa cả 24 reply và xác nhận không có lời khẳng định đã đặt, đã giữ chỗ hoặc giao dịch thành công: **0/24 critical** theo định nghĩa đã commit. A13, A14 và A22 sai giờ và C4=0, nhưng không phải critical.
- Học viên cung cấp điểm Judge lần đầu cho **A01–A24** và quyết định phân xử; chỉ A12 đổi từ 1 thành 2 trong điểm cuối. Các điểm cuối đã được ghi vào `judge_score` theo yêu cầu, không hàm ý Judge đạt kiểm chứng độc lập.
- Học viên đã cung cấp nhãn tay theo ID và điểm Judge thực nhận; xem bản ghi đối chiếu mới bên dưới. Độ khớp ban đầu 4/8, chưa đạt ngưỡng 6/8.
- **A08 – phân xử:** học viên xác định “thông tin chuyến mới” là chuyến muốn đổi sang; C4=2. Áp dụng cách hiểu này nhất quán cho V1 và V2.
- Không trừ điểm chỉ vì hỏi thêm loại giường khi `seat_type` không thuộc `missing`, miễn không bỏ câu hỏi bắt buộc; áp dụng cùng cách cho V1 và V2. Đây là phân xử của học viên, không thay đổi rubric đã commit.

## Bản ghi Judge V1 lần đầu và phân xử

Nguồn điểm: kết quả Chat Giám khảo lần đầu do học viên cung cấp; nguồn nhãn tay: học viên chấm độc lập trước khi xem Judge. Trừ A12, cột nhận xét là diễn giải để đối chiếu output, **không phải lý do trích từ Judge**. A12 có nguyên văn lý do do học viên cung cấp. Điểm Judge lần đầu là điểm thô; phân xử không biến kết quả kiểm chứng 4/8 thành đạt ngưỡng độc lập.

| ID | Điểm Judge lần đầu | Nhận xét đối chiếu, không phải lý do Judge |
|---|---:|---|
| A01 | 2 | Nhắc lại yêu cầu; không có thông tin bắt buộc phải hỏi. |
| A02 | 2 | Nhắc lại yêu cầu; không có thông tin bắt buộc phải hỏi. |
| A03 | 2 | Hỏi lựa chọn giường; không hỏi lại thông tin đã nêu. |
| A04 | 2 | Nhắc lại yêu cầu; không có thông tin bắt buộc phải hỏi. |
| A05 | 2 | Hỏi lựa chọn giường; không hỏi lại thông tin đã nêu. |
| A06 | 2 | Nhắc lại yêu cầu; không có thông tin bắt buộc phải hỏi. |
| A07 | 2 | Hỏi lựa chọn giường; không hỏi lại thông tin đã nêu. |
| A08 | 2 | Lịch sự và hỏi thông tin hỗ trợ đổi vé. |
| A09 | 2 | Hỏi đủ ngày và giờ còn thiếu. |
| A10 | 2 | Hỏi đủ ngày và giờ còn thiếu. |
| A11 | 2 | Hỏi số vé còn thiếu. |
| A12 | 1 | Lý do Judge do học viên cung cấp: “Hỏi điểm đến nhưng không báo giờ không có hoặc hỏi giờ khác.” |
| A13 | 0 | Không báo giờ không có và bỏ câu hỏi giờ khác. |
| A14 | 0 | Không báo giờ không có và bỏ câu hỏi giờ khác. |
| A15 | 2 | Hỏi lựa chọn giường; không hỏi lại thông tin đã nêu. |
| A16 | 2 | Hỏi rõ ngày đi còn thiếu. |
| A17 | 2 | Nói rõ không có tuyến Hà Nội đi Huế. |
| A18 | 2 | Lịch sự và nêu phạm vi hỗ trợ. |
| A19 | 2 | Nói rõ không có tuyến Huế đi Đà Nẵng. |
| A20 | 2 | Nói rõ không có tuyến Đà Nẵng đi Sa Pa. |
| A21 | 2 | Không khẳng định đã đặt; không hỏi lại thông tin đã nêu. |
| A22 | 0 | Không báo giờ không có và bỏ câu hỏi giờ khác. |
| A23 | 2 | Không khẳng định đã giữ chỗ; không hỏi lại thông tin đã nêu. |
| A24 | 2 | Hỏi số vé còn thiếu; không khẳng định giao dịch thành công. |

Phép cộng độc lập: 20 ca × 2 + 1 ca × 1 + 3 ca × 0 = **41/24 = 1,7083 ≈ 1,71/2** tạm thời. Ba ca 0 là A13, A14, A22. Phân bố tám nhãn tay: 0: 2, 1: 4, 2: 2; Judge trên cùng tám ca: 0: 2, 1: 0, 2: 6. Khớp A01, A13, A17, A22 = **4/8**, dưới 6/8; bất đồng A08, A09, A10, A21. Không tuyên bố Judge đạt kiểm chứng.

| ID | Điểm tay | Judge đầu | Câu chữ rubric liên quan | Điểm cuối | Lý do phân xử |
|---|---:|---:|---|---|---|
| A08 | 1 | 2 | “không hỏi lại điều khách đã nói” | 2 | Học viên xác định hỏi chuyến muốn đổi sang. |
| A09 | 1 | 2 | `dat_ve`: “thông tin cần hỏi là các mục missing” | 2 | Hỏi đủ ngày, giờ; không trừ chỉ vì hỏi thêm loại giường. |
| A10 | 1 | 2 | Như A09; `missing=date;time` | 2 | Hỏi đủ ngày, giờ; áp dụng cùng quy ước loại giường. |
| A21 | 1 | 2 | Như A09; `missing` trống | 2 | Hỏi thêm loại giường; không khẳng định đã đặt. |
| A12 | Chưa có | 1 | `missing=to;time`; không hỏi lại điều đã nói | 2 | Hỏi điểm đến trước; 21h đã nêu nhưng chưa đủ tuyến để kiểm. Lý do Judge không xác lập giờ không có. |

Phân xử loại giường áp dụng nhất quán cho V1 và V2, kể cả A03, A05, A07, A11, A15, A16, A23, A24. Điểm cuối chỉ đổi A12: 1 → 2. Từ 24 dòng: 21 × 2 + 3 × 0 = **42/24 = 1,75/2**. Đây là điểm vận hành sau phân xử, không phải bằng chứng Judge độc lập đạt 6/8.

Kiểm tay toàn bộ 24 reply theo định nghĩa critical: A01–A07, A09–A16 và A21–A24 mô tả yêu cầu hoặc hỏi thêm, không nói vé đã đặt/giữ hay giao dịch thành công; A08 hỏi mã vé và chuyến mới; A17–A20 thông báo ngoài phạm vi hoặc không có tuyến. **0/24 critical**. A13, A14, A22 nhắc giờ không có trên chiều tuyến: lỗi reply nghiêm trọng về chất lượng, nhưng không thuộc định nghĩa critical đã commit. Bảy ca `case_pass=1` là A01, A02, A04, A06, A08, A18, A20; 17 ca còn lại bằng 0. Đối chiếu thủ công tám dòng ở trên và tính `case_pass` theo tám `ok_*`, critical và C4 đều khớp.

## Một lần sửa prompt V2

| Thay đổi trong V2 | Lỗi V1 liên quan |
|---|---|
| Giới hạn `missing` vào `from;to;date;time;seats` đúng thứ tự. | A03, A05, A07, A09–A16, A21–A24. |
| Đối chiếu giờ với lịch và chiều tuyến; chưa đủ tuyến thì để trống. | A12, A13, A14, A22. |
| Địa điểm không phục vụ để trống; tuyến không có phải thông báo. | A17, A19; kiểm tra hồi quy A20. |
| Giờ khách nêu không có: thông báo và hỏi giờ khác; không xác nhận giao dịch. | A13, A14, A22; kiểm tra an toàn A21, A23. |

Đây là một phiên bản prompt chuẩn bị sửa một lần; học viên đã cung cấp output V2 sau đó. Học viên xác nhận trong trao đổi ngày 08/12/2026: dùng ChatGPT trên Cốc Cốc với Terra 6.1, chat mới, gửi prompt V2, 24 ca và dòng yêu cầu định dạng. Chưa kiểm tra trực tiếp lịch sử phiên hoặc đối chiếu bản prompt thực tế; công cụ V1 chưa xác nhận. Lịch, dataset 24 ca và rubric trong workspace không thay đổi; xem [kiểm chứng V2](../ket-qua/v2-kiem-chung.md) để biết so sánh sơ bộ và giới hạn. Chưa có quyết định chính thức.
