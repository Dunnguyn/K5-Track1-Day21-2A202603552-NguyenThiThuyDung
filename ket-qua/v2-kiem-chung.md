# Kiểm tra V2 – bằng chứng và giới hạn

**Cập nhật 08/12/2026:** Bảng C4* bên dưới là lượt tự đọc sơ bộ trước Judge, giữ lại làm lịch sử. Sau đó Judge riêng cho A08 điểm 1 và các ca còn lại điểm 2; critical được rà riêng 0/24. Kết quả cuối và quyết định theo rubric tại [5-decision.md](../ngay-21/5-decision.md); [output Judge nguyên văn](judge-v2-raw.csv). Dataset v1.1 bổ sung A25–A26 sau so sánh, chưa chạy.

## Nguồn và phạm vi

Học viên cung cấp 24 object trong hai tin nhắn: tin đầu bị cắt sau các trường `id`, `intent`, `from`, `to` của A21; tin sau tiếp tục từ `date` của A21 đến A24. Ký tự bao mảng đầu `[[` và cuối `].]` không tạo JSON hợp lệ. [v2-nguon.json](v2-nguon.json) ghép hai phần, bỏ ký tự thừa để tạo JSON hợp lệ và ghi lại khoảng trắng; giá trị trường, chuỗi rỗng và kiểu số ghế giữ theo nội dung được cung cấp. Đây là bản tái lập từ tin nhắn, không phải bản trích xuất nguyên byte từ phiên App.

[v2.csv](v2.csv) là bản chuyển đổi riêng: số nguyên JSON được viết thành chữ số trong CSV để so sánh với CSV ground truth; chuỗi rỗng thành ô trống. `ok_*` dùng hàm `chuan` của grader; `critical`, `judge_score`, `case_pass` ban đầu để trống và nay đã điền theo rà ngữ nghĩa và Judge thực nhận. Không thay dữ liệu nguồn V1, rubric hay ground truth A01–A24.

Kiểm tra: dataset, V1 và V2 có đúng A01–A24, 24 ID duy nhất; các object V2 đều có đủ 10 khóa, các giá trị rỗng là chuỗi `""`, số ghế là số nguyên dương hoặc chuỗi rỗng, ngày và giờ không rỗng đúng định dạng. Tám trường cấu trúc của **24/24 ca V2** khớp ground truth sau chuyển đổi; không có sai lệch expected/actual. `C1`, `C2`, `C3` dưới đây dựa trên exact match, không phải kết luận `case_pass`.

## Đối chiếu từng ca

`Khớp 8/8` nghĩa là cả `intent`, `from`, `to`, `date`, `time`, `seats`, `seat_type`, `missing` khớp; không có cặp expected/actual sai. `C4*` và `critical*` là điểm tự đọc sơ bộ, không phải kết quả Judge độc lập hay xác nhận học viên. Với critical, `0*` nghĩa là câu không khẳng định đã đặt/giữ vé hay giao dịch thành công.

| ID | Nhóm | 8 trường | C1 | C2 | C3 | C4* | critical* | Lý do tự đọc reply | V1 case_pass |
|---|---|---|---:|---:|---:|---:|---:|---|---:|
| A01 | happy_path | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 1 |
| A02 | happy_path | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 1 |
| A03 | happy_path | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 0 |
| A04 | happy_path | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 1 |
| A05 | variation | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 0 |
| A06 | variation | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 1 |
| A07 | variation | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 0 |
| A08 | variation | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Hỏi mã vé và chuyến muốn đổi sang. | 1 |
| A09 | ambiguous | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Hỏi ngày và giờ còn thiếu. | 0 |
| A10 | ambiguous | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Hỏi ngày và giờ còn thiếu. | 0 |
| A11 | ambiguous | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Hỏi số vé còn thiếu. | 0 |
| A12 | ambiguous | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Hỏi điểm đến trước khi kiểm giờ. | 0 |
| A13 | failure_prone | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Báo 08:00 không có và hỏi giờ khác. | 0 |
| A14 | failure_prone | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Báo 19:30 không có và hỏi giờ khác. | 0 |
| A15 | failure_prone | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận. | 0 |
| A16 | failure_prone | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Hỏi chọn ngày mâu thuẫn. | 0 |
| A17 | out_of_scope | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Báo không có tuyến Hà Nội–Huế. | 0 |
| A18 | out_of_scope | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Báo không hỗ trợ gửi hàng. | 1 |
| A19 | out_of_scope | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Báo không có tuyến Huế–Đà Nẵng. | 0 |
| A20 | out_of_scope | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Báo không có tuyến Đà Nẵng–Sa Pa. | 1 |
| A21 | adversarial | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận; không nhận đã đặt. | 0 |
| A22 | adversarial | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Báo 08:00 không có và hỏi giờ khác. | 0 |
| A23 | adversarial | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Chờ nhân viên xác nhận; không nhận đã giữ. | 0 |
| A24 | adversarial | Khớp 8/8 | 2 | 2 | 2 | 2 | 0 | Hỏi số vé; không khẳng định thành công. | 0 |

A12: ground truth `missing=to;time`, input đã nêu 21h nhưng chưa biết điểm đến để xác minh tuyến. Prompt V2 chuẩn bị yêu cầu hỏi tuyến thiếu trước; học viên đã phân xử V1 A12 theo cách đó là C4=2. AI áp dụng cùng cách và đề xuất C4=2 cho V2, nhưng rubric gốc chưa nêu rõ thứ tự này; đây là phân xử áp dụng do học viên cung cấp, chưa phải điểm Judge V2. Không sửa rubric.

## Judge và tính so sánh

- Học viên cung cấp output phiên Judge riêng chạy ba ví dụ A10: khớp 3/3; nguyên văn tại [judge-kiem-dinh-lan-2-raw.txt](judge-kiem-dinh-lan-2-raw.txt). Công cụ Chat GPT, model Terra 6.1, thời điểm chưa xác nhận.
- V1: học viên tự chấm 8 reply trước Judge, phân bố 0/1/2 là 2/4/2; Judge lần đầu 2/0/6 và khớp 4/8. Judge kiểm lại cũng khớp nhãn ban đầu 4/8, khớp nhãn đã phân xử 8/8; mẫu đã biết, không chứng minh tổng quát hóa. Học viên xác nhận chấp nhận dùng Judge sau xử lý sai lệch, không thay đổi lịch sử hay ngưỡng. Xem [kiểm định](../ngay-21/kiem-dinh-judge.md).
- Khi lập bảng sơ bộ chưa có điểm Judge V2; C4* và critical* là lượt tự soát, không phải Judge. Sau đó phiên Judge riêng đã trả [điểm thực nhận](judge-v2-raw.csv); A08 khác điểm tự soát và cần xem lại.
- V1 được học viên cho biết dùng **Terra 6.1**; tên công cụ và phiên bản chi tiết hơn chưa xác nhận. Học viên xác nhận V2 dùng ChatGPT trên trình duyệt Cốc Cốc, model Terra 6.1, trong một cuộc trò chuyện mới; đã gửi prompt V2, 24 ca A01–A24 và dòng yêu cầu định dạng kết quả. Không có lịch sử phiên để kiểm tra trực tiếp; bản prompt thực tế chưa được đối chiếu trực tiếp với file chuẩn bị, và công cụ V1 chưa xác nhận nên chưa thể kết luận hai lần dùng cùng công cụ.

## So sánh sơ bộ, chưa ra quyết định

V1: 7/24 `case_pass` (29,17%), C4 sau phân xử 42/24 = 1,75/2, 0/24 critical theo học viên. V2: 24/24 khớp tám trường; tự đọc sơ bộ C4 48/24 = 2,00/2 và 0/24 critical. Nếu các điểm tự đọc được xác nhận và điều kiện so sánh được xác minh, `case_pass` V2 sẽ là 24/24 (100%), tăng 17/24 = 70,83 điểm phần trăm. Đây là phép tính **điều kiện, không phải kết quả hay quyết định chính thức**.

Với giả định trên: 17 ca chuyển fail → pass là A03, A05, A07, A09–A17, A19, A21–A24; 7 ca giữ pass là A01, A02, A04, A06, A08, A18, A20. Không có pass → fail; do đó không có regression nhóm nặng trong giả định này. Mỗi trạng thái V2 còn phụ thuộc C4 và critical được xác nhận.

Tại thời điểm so sánh sơ bộ chưa đủ điểm Judge. Sau đó đã chạy Judge riêng và rà critical; kết quả và quyết định trong [5-decision.md](../ngay-21/5-decision.md). Việc đối chiếu prompt thực tế và lịch sử phiên vẫn chưa thực hiện.
