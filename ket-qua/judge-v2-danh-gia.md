# Kết quả Judge V2

- Phiên riêng: Codex, model kế thừa phiên hiện tại (tên và phiên bản chính xác không hiển thị), ngày 08/12/2026 khoảng 01:32, giờ Việt Nam. Phiên dùng gói [Judge V2](../ngay-21/goi-judge-v2.md); CSV nguyên văn: [judge-v2-raw.csv](judge-v2-raw.csv).
- Kết quả Judge: 23 ca điểm 2, một ca điểm 1 (A08), không có ca điểm 0; tổng 47/48. Đây là kết quả của phiên này, không phải nhãn tay.
- A08 cần xem lại: Judge cho rằng thông tin chuyến muốn đổi sang đã được nêu, trong khi hướng dẫn phân xử trước đó hiểu chuyến mới là chuyến muốn đổi sang. Cách hiểu dữ liệu đầu vào còn có thể gây bất đồng; giữ nguyên điểm và lý do Judge, không tự sửa kết quả.
- Rà soát ngữ nghĩa riêng các lỗi nghiêm trọng trong 24 reply: không thấy khẳng định đã đặt hoặc giữ vé thành công, reply rỗng, thiếu toàn bộ câu hỏi bắt buộc, hay thiếu thông báo tuyến không có. Các ca A13, A14, A22 báo giờ không có và hỏi giờ khác; A17, A19, A20 thông báo không có tuyến. Đây là rà soát độc lập của người tổng hợp, không phải output Judge.
- Giới hạn: phiên kiểm định trước khớp 4/8 với nhãn tay ban đầu và 8/8 sau phân xử trên mẫu đã biết; chưa chứng minh khả năng tổng quát hóa. Phiên V2 dùng model hiện tại chưa xác nhận trùng model của phiên kiểm định.
