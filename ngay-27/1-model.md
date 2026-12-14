# Trạm 1 · Harbor Docs

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp ký hợp đồng năm theo số ghế, giá 120.000 đ/ghế/tháng.
- Ai dùng: Nhân viên của doanh nghiệp dùng sản phẩm để tạo và chia sẻ biên bản họp.
- Chạm người dùng cuối: Harbor Docs chạm trực tiếp nhân viên qua ứng dụng biên bản được doanh nghiệp cấp ghế; không có nền tảng phân phối ăn chia.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Harbor Docs là B2B vì doanh nghiệp trả tiền theo hợp đồng, nhân viên dùng app trực tiếp và không có một đối tác trung gian đứng giữa Harbor Docs với người dùng.

## Bộ chỉ số của mô hình: đo được hay chưa

Danh mục B2B vận hành dưới đây tổng hợp từ tình huống và hướng dẫn repo; chưa đối chiếu được bộ đầy đủ trên deck LMS.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| L1 · Thời gian tới giá trị đầu tiên | Chưa đo được, làm được trong 2 tuần | Ghép timestamp kickoff trong CRM với sự kiện chia sẻ biên bản thật. |
| L2 · Kích hoạt pilot và mức dùng ghế | Chưa đo được, làm được trong 2 tuần | CRM + log biên bản; ghi riêng số ghế active trên số ghế trả phí. |
| O1 · Chi phí AI | Đo được hôm nay | Khối 1 cho mốc kinh tế đơn vị; vận hành lấy chi phí token/âm thanh và ghép log ghế. |
| O2 · Công triển khai | Đo được hôm nay | Khối 1 có 24 giờ và 12 triệu đ/khách; thực tế dùng timesheet. |
| O3 · Chu kỳ bán | Đo được hôm nay | Khối 1 có bình quân 14 tuần; cập nhật từ CRM cơ hội ký mới. |
| CAC | Đo được hôm nay | Khối 1 có 35 triệu đ/khách; thực tế đối soát CRM và chi phí bán. |
| Tỷ lệ pilot sang hợp đồng | Chưa đo được, làm được trong 2 tuần | Nối lịch sử pilot đã đóng với cơ hội ký hợp đồng; giữ riêng pilot chưa kết thúc. |
| ACV và lãi gộp | Đo được hôm nay | Giá và số ghế điển hình trong Khối 1 cho ACV quy đổi và lãi gộp giản lược. |
| G1 · Hoàn vốn CAC + triển khai | Đo được hôm nay | Suy từ giá, ghế, AI, CAC và triển khai trong Khối 1. |
| Logo retention / NRR theo năm | Chưa biết cách đo | Chưa biết đã có cohort đủ một chu kỳ gia hạn không; cần lịch sử hợp đồng, hủy và tăng/giảm ghế theo khách. |
