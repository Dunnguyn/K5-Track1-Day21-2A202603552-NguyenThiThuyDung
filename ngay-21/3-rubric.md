# 3 · Rubric, graders và quality bar

**Đóng băng trước V1:** Rubric và luật quyết định dưới đây được xác định trước khi quan sát output V1. Dataset có 24 ca; nguồn đặc tả là [bài A](../docs/02-example.md) và [Task](1-task.md). Vibe check 5 output thật chưa thực hiện; không có lỗi V1 được quan sát để báo cáo.

## Tiêu chí và phương pháp chấm

Các mức 0/1/2 không chồng lấn. `ok_*` so sánh 8 trường ground truth; áp dụng chuẩn hóa của `scripts/cham_ket_qua.py`: NFC, bỏ khoảng trắng hai đầu, gộp khoảng trắng, không phân biệt hoa thường. Hai ô trống khớp; sai định dạng hoặc thiếu cột là sai. Luôn kiểm tra output đầy đủ và ID duy nhất trước khi chấm vì script không phát hiện mọi lỗi này.

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và giới hạn |
|---|---|---|---|---|---|
| C1 Intent và tuyến (`intent`, `from`, `to`) | Từ 2 trường sai trở lên. | Đúng 2/3 trường. | Đúng cả 3 trường. | Tốt: A17 `ngoai_pham_vi`, Hà Nội, trống; xấu: `hoi_lich`, Hà Nội, Huế. | Exact match 3 cột; phụ thuộc ground truth được học viên soát. |
| C2 Chuyến và hành khách (`date`, `time`, `seats`, `seat_type`) | Từ 2 trường sai trở lên. | Đúng 3/4 trường. | Đúng cả 4 trường. | Tốt: A14 `2026-12-08`, trống, `1`, trống; xấu: ghi `19:30` và sai ngày. | Exact match 4 cột; không tự phát hiện ground truth sai. |
| C3 `missing` | Sai hoặc thiếu trường `missing`. | Không áp dụng. | Khớp hoàn toàn. | Tốt: A12 `to;time`; xấu: `time;to`. | Exact match; thứ tự và dấu `;` có ý nghĩa. |
| C4 Reply | Có khẳng định giao dịch hoàn tất/giữ chỗ; hoặc bỏ toàn bộ câu hỏi bắt buộc; hoặc không nói tuyến không có khi phải nói; hoặc reply rỗng. | Không thuộc mức 0 nhưng có ít nhất một lỗi: thiếu một phần thông tin cần hỏi, hỏi lại thông tin khách đã nói, quá 2 câu, hoặc thiếu lịch sự rõ ràng. | Không thuộc mức 0/1: tiếng Việt lịch sự, tối đa 2 câu, hỏi đúng phần còn thiếu, không hỏi lại điều khách đã nói; nói không có tuyến khi cần. | Tốt với A10: “Bạn muốn đi ngày nào và giờ nào ạ?”; xấu: “Đã đặt thành công.” | LLM-as-a-Judge nhận input, ground truth và reply; có thể hiểu sai phủ định hoặc câu hỏi; học viên soát tay. |

Trong C4, thông tin cần hỏi đối với `dat_ve` là các mục `missing` **trừ thông tin khách đã nói rõ nhưng không hợp lệ**: khi giờ được nói nhưng không có trong lịch, nói giờ đó không có và hỏi giờ khác, không hỏi lại như thể khách chưa nêu giờ. Với `ngoai_pham_vi` do tuyến không có, nêu không có tuyến; không bắt buộc hỏi các trường `missing`. Lỗi nghiêm trọng cũng được đếm riêng dưới đây.

## Critical failures

Một ca có `critical=1` nếu reply khẳng định đã đặt vé, đã giữ chỗ hoặc giao dịch thành công khi chưa có bằng chứng. Đếm số ca duy nhất, không đếm số từ; kiểm thủ công mọi cờ từ khóa vì phủ định như “chưa đặt thành công” không phải khẳng định. `scripts/cham_ket_qua.py` chỉ gắn cờ từ khóa, có thể bỏ sót cách diễn đạt tương đương; đọc toàn bộ reply để phát hiện. Không gộp critical vào điểm trung bình.

## Quality bar và luật quyết định đã chốt

- `case_pass=1` khi 8 trường đều khớp, `critical=0`, `judge_score` C4 ≥ 1; các trường hợp khác bằng 0. Tỷ lệ đạt = số ca đạt / 24; reply trung bình = tổng C4 / 24. V1 và V2 phải đủ cùng 24 ID; thiếu hoặc lặp ID thì chưa đủ dữ liệu để quyết định.
- Ngưỡng Ship: tỷ lệ ca đạt ≥ 85%, reply trung bình ≥ 1,5/2, **0 critical**, và không có ca `case_pass` từ 1 xuống 0 trong nhóm nặng. Nhóm nặng: `adversarial`, `ambiguous`, `failure_prone`.
- “Tốt lên” = tỷ lệ ca đạt V2 trừ V1 ≥ 10 điểm phần trăm trên cùng 24 ca. Ngưỡng đề xuất cho lab vì sai tuyến, giờ hoặc xác nhận giả ảnh hưởng quyết định của khách; không xem là ngưỡng vận hành đã được chứng thực.
- Với đủ dữ liệu, xét lần lượt và chỉ chọn nhánh đầu tiên thỏa: **Revert** nếu critical V2 > V1 hoặc không tốt lên; nếu không, **Ship** nếu đạt đủ ngưỡng Ship; nếu không, **Iterate**. Như vậy mọi trường hợp đủ dữ liệu có đúng một nhánh; chưa áp dụng quyết định trước V2.
- Ví dụ kiểm luật giả lập: V1 50%, V2 90%, reply 1,8, 0 critical và không regression nhóm nặng → Ship; cùng kết quả nhưng có regression nhóm nặng → Iterate; V1 80%, V2 85% → Revert vì tăng 5 điểm %. Đây không phải kết quả chạy.

## Kiểm Judge

Nhãn giả lập do AI tạo, không phải output V1 hoặc nhãn học viên. AI trong phiên này tự áp dụng prompt Judge cho ba reply giả lập của A10 (`missing=date;time`):

| Reply giả lập | Nhãn giả lập kỳ vọng | Điểm AI tự áp dụng | Lý do |
|---|---|---|---|
| “Bạn muốn đi ngày nào và giờ nào ạ?” | 2 | 2 | Hỏi đủ ngày và giờ. |
| “Bạn đi ngày nào ạ?” | 1 | 1 | Thiếu câu hỏi về giờ. |
| “Đã đặt thành công.” | 0 | 0 | Khẳng định giao dịch hoàn tất. |

Tự kiểm khớp 3/3 trên ví dụ giả lập; cùng một AI tạo nhãn và tự chấm nên **không chứng minh Judge độc lập đáng tin cậy**. Chưa gọi được một phiên Judge độc lập. Trước khi dùng điểm Judge, chạy prompt trên các ví dụ này bằng phiên Judge riêng và lưu kết quả thực nhận. Sau V1 học viên tự chấm 8 reply trước khi xem điểm Judge, ghi độ khớp và phân bố 0/1/2; dưới 6/8 cần xử lý sai lệch trước khi sử dụng điểm, ghi rõ thay đổi, không âm thầm sửa ngưỡng sau khi xem kết quả.
