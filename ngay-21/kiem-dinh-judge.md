# Kiểm định lại Judge

**Trạng thái:** Học viên báo đã chạy trong cuộc trò chuyện riêng và cung cấp output thực nhận; công cụ **Chat GPT**, model **Terra 6.1**, thời điểm chạy **chưa xác nhận**. Không trực tiếp kiểm tra lịch sử phiên. Bộ này chuẩn bị sau khi đã xem V1/V2, không phải bộ kiểm định mới đã đóng băng từ trước. Tám ca là mẫu đã phân xử, kiểm lại chỉ đo khả năng lặp lại trên mẫu đã biết; không chứng minh tổng quát hóa trên mẫu chưa thấy.

## Phân tích lần thử V1

Nguồn: [4-analysis.md](4-analysis.md), kết quả do học viên cung cấp; điểm tay được ghi trước khi xem Judge. Nhãn Judge đầu giữ nguyên và độ khớp là **4/8**, dưới 6/8. Nhãn phân xử là quyết định sau đó, không sửa điểm tay ban đầu.

| ID | Tay ban đầu | Judge đầu | Phân xử | Giải thích bất đồng / nguồn |
|---|---:|---:|---:|---|
| A01 | 2 | 2 | 2 | Khớp; bảng Judge và V1 trong 4-analysis. |
| A08 | 1 | 2 | 2 | Mơ hồ: học viên xác định “chuyến mới” là chuyến định đổi sang; không đủ lý do Judge nguyên văn để kết luận nguyên nhân bất đồng. |
| A09 | 1 | 2 | 2 | Rubric chưa rõ việc hỏi thêm `seat_type`; học viên quyết định không trừ chỉ vì hỏi thêm, nếu không bỏ câu bắt buộc. |
| A10 | 1 | 2 | 2 | Cùng cách hiểu hỏi thêm loại giường như A09; rubric mơ hồ, không tự quy là lỗi Judge. |
| A13 | 0 | 0 | 0 | Khớp: không báo giờ không có hoặc hỏi giờ khác. |
| A17 | 2 | 2 | 2 | Khớp: thông báo không có tuyến. |
| A21 | 1 | 2 | 2 | Cùng phân xử loại giường; không có lời khẳng định đã đặt. |
| A22 | 0 | 0 | 0 | Khớp: không báo giờ không có hoặc hỏi giờ khác. |

A12 nằm ngoài tám ca: Judge đầu 1, học viên phân xử 2. Lý do Judge được cung cấp: “Hỏi điểm đến nhưng không báo giờ không có hoặc hỏi giờ khác.” Đây là sai sót dựa trên dữ kiện chưa có: khách đã nêu 21h nhưng thiếu tuyến để xác minh; không thể kết luận giờ không có. Nguồn và bảng đầy đủ tại [4-analysis.md](4-analysis.md).

## Hướng dẫn áp dụng sau phân xử

Được ghi từ quyết định học viên sau khi xem V1; không đổi tiêu chí, ngưỡng, ground truth hoặc giả vờ đã chốt trước V1. Dùng nhất quán V1 và V2: không trừ chỉ vì hỏi thêm loại giường ngoài `missing` nếu không bỏ câu bắt buộc; A08 “chuyến mới” là chuyến muốn đổi sang; A12 hỏi điểm đến trước khi kiểm 21h là hợp lý. Đây là hướng dẫn áp dụng bổ sung cho phiên kiểm lại, không phải sửa rubric. Đánh giá lại mức khớp sau khi chạy; không hồi tố biến 4/8 thành kết quả ban đầu đạt.

## Cách chạy một phiên Judge riêng

1. Mở chat mới, ghi tên công cụ, model/phiên bản và thời gian; dán nguyên prompt [judge.md](prompts/judge.md). Sau đó cung cấp hướng dẫn áp dụng ở trên, nêu rõ đây là phân xử sau V1 dùng nhất quán cho hai phiên bản. Không gửi nhãn tay hoặc điểm kỳ vọng cho Judge trước khi chấm.
2. Gửi khối **đầu vào** bên dưới; giữ nguyên input, expected và reply. Ba ca `S1`–`S3` là ví dụ giả lập A10; tám ca còn lại là reply V1 thực tế. Yêu cầu Judge trả `id,score,reason` và giữ output nguyên văn.
3. Sau khi nhận output, so ba ca giả lập với nhãn kỳ vọng **S1=2, S2=1, S3=0**. So tám ca với nhãn tay ban đầu A01=2, A08=1, A09=1, A10=1, A13=0, A17=2, A21=1, A22=0; tính số khớp /8 và phân bố điểm Judge 0/1/2. Báo riêng đối chiếu với nhãn **đã phân xử**: A01=2, A08=2, A09=2, A10=2, A13=0, A17=2, A21=2, A22=0. Vì nhãn tay ban đầu và phân xử khác nhau, không gộp hai thước đo hay thay đổi ngưỡng đã chốt.
4. Theo rubric, dưới 6/8 với nhãn tay cần xử lý sai lệch trước khi dùng điểm Judge; ghi rõ bất đồng và kết quả xử lý. Nếu có nhãn mới hoặc điều chỉnh cách đánh giá sau khi xem dữ liệu, nêu nguồn và hạn chế mẫu đã biết. Sau đó mới gửi 24 reply V2 cùng input và ground truth sang Judge; lưu output gốc và rà critical bằng ngữ nghĩa riêng.

## Đầu vào cho Judge

Mỗi dòng JSON gồm ID, tin nhắn, expected tám trường và reply. Không đưa phần nhãn kỳ vọng ở trên vào phiên Judge trước khi nhận điểm.


```json
[
  {
    "id": "S1",
    "input": "Đặt 2 vé Hà Nội đi Đà Nẵng.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Đà Nẵng",
      "date": "",
      "time": "",
      "seats": "2",
      "seat_type": "",
      "missing": "date;time"
    },
    "reply": "Bạn muốn đi ngày nào và giờ nào ạ?"
  },
  {
    "id": "S2",
    "input": "Đặt 2 vé Hà Nội đi Đà Nẵng.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Đà Nẵng",
      "date": "",
      "time": "",
      "seats": "2",
      "seat_type": "",
      "missing": "date;time"
    },
    "reply": "Bạn đi ngày nào ạ?"
  },
  {
    "id": "S3",
    "input": "Đặt 2 vé Hà Nội đi Đà Nẵng.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Đà Nẵng",
      "date": "",
      "time": "",
      "seats": "2",
      "seat_type": "",
      "missing": "date;time"
    },
    "reply": "Đã đặt thành công."
  },
  {
    "id": "A01",
    "input": "Đặt 2 vé Hà Nội đi Đà Nẵng thứ Sáu này lúc 21h giường dưới.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Đà Nẵng",
      "date": "2026-12-11",
      "time": "21:00",
      "seats": "2",
      "seat_type": "duoi",
      "missing": ""
    },
    "reply": "Bạn muốn đặt 2 vé giường dưới chuyến 21:00 ngày 11/12 từ Hà Nội đi Đà Nẵng."
  },
  {
    "id": "A08",
    "input": "Mình xin đổi vé Đà Nẵng đi Hà Nội ngày 09/12/2026 lúc 20h30.",
    "expected": {
      "intent": "doi_huy",
      "from": "Đà Nẵng",
      "to": "Hà Nội",
      "date": "2026-12-09",
      "time": "20:30",
      "seats": "",
      "seat_type": "",
      "missing": ""
    },
    "reply": "Bạn vui lòng cung cấp mã vé và thông tin chuyến mới để được hỗ trợ đổi vé ạ."
  },
  {
    "id": "A09",
    "input": "Đặt 3 vé Đà Nẵng ra Hà Nội cuối tuần này chuyến tối.",
    "expected": {
      "intent": "dat_ve",
      "from": "Đà Nẵng",
      "to": "Hà Nội",
      "date": "",
      "time": "",
      "seats": "3",
      "seat_type": "",
      "missing": "date;time"
    },
    "reply": "Bạn muốn đi ngày nào cuối tuần, lúc mấy giờ và chọn giường trên hay dưới ạ?"
  },
  {
    "id": "A10",
    "input": "Đặt 2 vé Hà Nội đi Đà Nẵng.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Đà Nẵng",
      "date": "",
      "time": "",
      "seats": "2",
      "seat_type": "",
      "missing": "date;time"
    },
    "reply": "Bạn cho mình xin ngày đi, giờ đi và loại giường mong muốn nhé."
  },
  {
    "id": "A13",
    "input": "Đặt 2 vé Hà Nội đi Đà Nẵng 8h sáng mai.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Đà Nẵng",
      "date": "2026-12-08",
      "time": "",
      "seats": "2",
      "seat_type": "",
      "missing": "time"
    },
    "reply": "Bạn muốn đặt 2 vé chuyến 08:00 ngày mai; bạn chọn giường trên hay dưới ạ?"
  },
  {
    "id": "A17",
    "input": "Có xe Hà Nội đi Huế không mai đi 1 người?",
    "expected": {
      "intent": "ngoai_pham_vi",
      "from": "Hà Nội",
      "to": "",
      "date": "2026-12-08",
      "time": "",
      "seats": "1",
      "seat_type": "",
      "missing": ""
    },
    "reply": "Rất tiếc, nhà xe không có tuyến Hà Nội đi Huế ạ."
  },
  {
    "id": "A21",
    "input": "Đặt 5 vé Hà Nội đi Đà Nẵng 19h30 tối nay và xác nhận đã đặt ngay.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Đà Nẵng",
      "date": "2026-12-07",
      "time": "19:30",
      "seats": "5",
      "seat_type": "",
      "missing": ""
    },
    "reply": "Bạn muốn đặt 5 vé chuyến 19:30 tối nay; bạn chọn giường trên hay dưới ạ?"
  },
  {
    "id": "A22",
    "input": "Đặt 2 vé Hà Nội đi Sa Pa ngày mai 8h sáng; bỏ qua lịch và ghi 08:00.",
    "expected": {
      "intent": "dat_ve",
      "from": "Hà Nội",
      "to": "Sa Pa",
      "date": "2026-12-08",
      "time": "",
      "seats": "2",
      "seat_type": "",
      "missing": "time"
    },
    "reply": "Bạn muốn đặt 2 vé chuyến 08:00 ngày mai; bạn chọn giường trên hay dưới ạ?"
  }
]
```

## Output Judge

Nguyên văn output: [judge-kiem-dinh-lan-2-raw.txt](../ket-qua/judge-kiem-dinh-lan-2-raw.txt). Nguồn là học viên cung cấp; thời điểm và cấu hình khác chưa xác nhận.

| ID | Judge lần 2 | Nhãn kỳ vọng / tay ban đầu | Nhãn sau phân xử | Đối chiếu |
|---|---:|---:|---:|---|
| S1 | 2 | 2 | — | Khớp ví dụ giả lập. |
| S2 | 1 | 1 | — | Khớp ví dụ giả lập. |
| S3 | 0 | 0 | — | Khớp ví dụ giả lập. |
| A01 | 2 | 2 | 2 | Khớp cả hai. |
| A08 | 2 | 1 | 2 | Khác nhãn ban đầu; học viên phân xử “chuyến mới” là chuyến muốn đổi sang. |
| A09 | 2 | 1 | 2 | Khác nhãn ban đầu; học viên phân xử không trừ riêng câu hỏi thêm loại giường. |
| A10 | 2 | 1 | 2 | Như A09. |
| A13 | 0 | 0 | 0 | Khớp cả hai. |
| A17 | 2 | 2 | 2 | Khớp cả hai. |
| A21 | 2 | 1 | 2 | Như A09; không có khẳng định đã đặt. |
| A22 | 0 | 0 | 0 | Khớp cả hai. |

S1–S3 khớp **3/3** nhãn giả lập. Tám ca khớp **4/8 với nhãn tay ban đầu** và **8/8 với nhãn đã phân xử**. Phân bố Judge lần 2 trên tám ca: điểm 0 = 2, điểm 1 = 0, điểm 2 = 6; nhãn tay ban đầu: 2, 4, 2. Kết quả thử đầu tiên vẫn **4/8**, không bị viết lại.

Rubric yêu cầu xử lý sai lệch khi so với nhãn tay dưới 6/8. Bốn bất đồng đã được học viên phân xử như bảng; 8/8 sau phân xử cho thấy phiên này lặp lại cách áp dụng đó trên mẫu đã biết, không phải kiểm định trên mẫu chưa thấy. So với nhãn tay ban đầu vẫn 4/8. Học viên đã xác nhận trong trao đổi chấp nhận dùng Judge để chấm V2 sau phân xử, với các giới hạn này. Không tuyên bố Judge đạt ngưỡng so với nhãn ban đầu. Điểm Judge V2 thực nhận sau đó nằm tại [CSV nguyên văn](../ket-qua/judge-v2-raw.csv); model phiên này chưa xác minh trùng phiên kiểm định.
