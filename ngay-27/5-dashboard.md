# Trạm 5 · Operating Dashboard

- Sản phẩm: Harbor Docs · số tháng đầu là tình huống giả định của đề
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Thời gian tới giá trị đầu tiên · chưa có số đúng định nghĩa · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Thời gian tới giá trị đầu tiên | Chưa đo; proxy: ký → dùng ở giao ban, trung vị 41 ngày trên 5 ca xong; P6 chưa xong sau 46 ngày | ≤7 ngày / >7–14 ngày / >14 ngày | TỰ TÍNH | O2 · 1–2 tuần | XÁM |
| BÁO SỚM | L2 | Kích hoạt pilot trong 14 ngày | Chưa có sự kiện chia sẻ và ngày kickoff theo cohort | chưa có mốc | TỰ ĐO | G1 · 4–8 tuần | XÁM |
| VẬN HÀNH | O1 | Chi phí AI/ghế active/tháng | 30.000 đ là giả định Khối 1, chưa có chi phí quan sát tháng đầu | ≤20.000 đ / >20.000–22.083⅓ đ / >22.083⅓ đ | TỰ TÍNH | G1 · 1 tháng | XÁM |
| VẬN HÀNH | O2 | Giờ kỹ sư triển khai/khách | 24 giờ là mốc Khối 1; chưa có timesheet tháng đầu | ≤20 giờ / >20–24 giờ / >24 giờ | TỰ TÍNH | G1 · 1 tháng | XÁM |
| VẬN HÀNH | O3 | Chu kỳ bán trung bình | 2 khách ký nhưng thiếu ngày đủ điều kiện và ngày ký trong CRM | ≤12 tuần / >12–14 tuần / >14 tuần | TỰ TÍNH | G1 · 1–2 tháng | XÁM |
| KẾT QUẢ | G1 | Hoàn vốn CAC + triển khai | Dự phóng K2 có 40 ghế: 47 triệu ÷ [40 × (120.000 − 30.000)] ≈ 13,06 tháng; chi phí từ Khối 1, giả định 40/40 active | ≤11 tháng / >11–12 tháng / >12 tháng | TỰ TÍNH |  | ĐỎ |

Tín hiệu phụ từ Khối 2: 2/5 pilot đã xong ký thật (40%, mẫu nhỏ); 2/7 cơ hội rớt ở bước an toàn/phòng mua (28,6%). Không suy ra trung vị L1 hoặc tốc độ bán từ hai tỷ lệ này.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 >14 ngày TRONG hai lần chốt tuần VÀ mỗi lần ≥5 khách hoàn tất THÌ tạm dừng thêm kickoff ngoài cam kết và dẫn khách làm biên bản thật; KHÔNG THÌ không giảm giá để che vấn đề.
2. ⏹ NẾU O1 >22.083⅓ đ TRONG hai lần chốt tuần VÀ mỗi lần ≥40 ghế active THÌ tắt tóm tắt bổ sung; KHÔNG THÌ không cắt kiểm chất lượng hay giấu retry.
3. ⏹ NẾU O2 >24 giờ TRONG 30 ngày VÀ ≥2 khách bàn giao có timesheet THÌ đóng băng nhận tích hợp riêng mới; KHÔNG THÌ không tặng giờ kỹ sư để đổi lấy chữ ký.
4. NẾU O3 >14 tuần TRONG một lần chốt tháng VÀ ≥2 hợp đồng đủ ngày CRM THÌ chốt checklist và mốc duyệt với bên mua; KHÔNG THÌ không sửa trạng thái cơ hội hoặc giảm giá để đi vòng mua hàng.
5. ⏹ NẾU G1 dự phóng >12 tháng TRONG một lần chốt tháng THÌ đóng băng đề xuất tăng ngân sách outbound gói 40 ghế và tính lại trần chi phí; KHÔNG THÌ không giảm giá hoặc lấy gói 120 ghế để che kết quả.

- GUARDRAIL: Khi rút L1, không nhân rộng nếu O1 >22.083⅓ đ/ghế active/tháng hoặc chưa đủ dữ liệu kiểm.
- LUẬT CHẠY ĐẦU TIÊN: Luật 5, vì K2 có 40 ghế và G1 dự phóng 13,06 >12 tháng ngay trong lần chốt mô phỏng; Luật 1 chưa chạy do 41 ngày chỉ là proxy, khác định nghĩa L1.

## Cổng 90 ngày

Ngày 0 là 14/12/2026; các file dưới đây là bằng chứng phải tạo ở thời điểm chốt cổng, không phải dữ liệu đã có.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 13/01/2027 | L2 · Kích hoạt pilot 14 ngày | ≥3/5 pilot trong cohort kiểm chứng đầu đạt trong 14 ngày | Export CRM ghép log chia sẻ, một dòng mỗi pilot và đủ timestamp; thiếu 5 pilot thì cổng chưa qua | FIX: sửa luồng kickoff một lần, cho khách hoàn thành biên bản thật trong buổi đầu. |
| Ngày 60 · 12/02/2027 | O1 · Chi phí AI/ghế active/tháng | ≤22.083⅓ đ/ghế active/tháng | Bảng chi phí hồi cứu 30 ngày ghép token/âm thanh và danh sách ghế active | PIVOT: giảm phạm vi tính năng gói chuẩn, thử bán biên bản cốt lõi thay cho nhiều bản tóm tắt. |
| Ngày 90 · 14/03/2027 | G1 · Hoàn vốn CAC + triển khai | ≤12 tháng | Bản tính cohort gói 40 ghế có hợp đồng, CRM, timesheet và đối soát chi phí AI | KILL: dừng chào bán gói chuẩn 40 ghế qua kênh outbound hiện tại. |

- KILL CRITERIA: Ngày 14/03/2027, nếu G1 của gói 40 ghế vẫn >12 tháng (hoặc chưa chứng minh được ≤12 tháng bằng dữ liệu đối soát), dừng chào bán mới qua kênh outbound hiện tại.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 | Timestamp kickoff + lần chia sẻ biên bản thật đầu tiên từng khách; tách đã hoàn tất và còn chờ. | 29/12/2026: đọc nhóm đầu có dữ liệu, tiếp tục theo dõi khách chưa hoàn tất. |
| L2 | Log chia sẻ gắn ID pilot và hai cohort đến đủ 14 ngày; chốt cả khách chưa đạt. | 12/01/2027: dự kiến đủ hai cohort. |
| O1 | Ghép chi phí theo tác vụ thật gồm retry với ID ghế active; đối soát hóa đơn AI. | 13/01/2027: đọc đủ 30 ngày. |
| O2 | Timesheet có loại công việc và ngày bàn giao, tính theo dự án hoàn tất. | 13/01/2027: báo số nếu có bàn giao. |
| O3 | Hai mốc CRM của hợp đồng mới, giữ cơ hội chưa kết thúc ngoài mẫu. | 13/01/2027: lần chốt đầu hoặc để tiếp XÁM nếu chưa đủ hợp đồng. |
