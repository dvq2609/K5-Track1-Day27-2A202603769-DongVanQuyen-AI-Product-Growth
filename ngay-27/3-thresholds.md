# Trạm 3 · Ngưỡng Harbor Docs

Nguồn dữ liệu: [Khối 1 bài B](../docs/02-bon-de.md#bài-b--harbor-docs-b2b). Giá 120.000 đ/ghế/tháng, 40 ghế, AI 30.000 đ/ghế active/tháng, 24 giờ triển khai = 12 triệu đ, CAC 35 triệu đ, bán 14 tuần, runway 9 tháng, mục tiêu hoàn vốn ≤12 tháng. Quy ước dùng 40/40 ghế active để định ngân sách thận trọng; lãi gộp giản lược chưa trừ chi phí trực tiếp khác nếu có. Vạch xanh là mục tiêu nội bộ có đệm, không phải benchmark ngành.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Thời gian tới giá trị đầu tiên | ≤7 ngày | >7 đến ≤14 ngày | >14 ngày | TỰ TÍNH: xem phép tính L1 | Khách nên trải nghiệm giá trị trong một tuần và không tiêu hết sức triển khai cho ca sử dụng đầu tiên. |
| L2 | Kích hoạt pilot trong 14 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo hai cohort tuần từ 15/12/2026, dự kiến có mốc ngày 12/01/2027 | Không dùng tỷ lệ khi chưa có hai nhóm kickoff đủ tuổi và chưa ghi nhận nhất quán sự kiện chia sẻ thật. |
| O1 | Chi phí AI/ghế active/tháng | ≤20.000 đ | >20.000 đến ≤22.083⅓ đ | >22.083⅓ đ | TỰ TÍNH: xem phép tính O1 | Vượt trần làm mất mục tiêu hoàn vốn 12 tháng tại mức dùng 40/40 ghế. |
| O2 | Giờ kỹ sư triển khai/khách | ≤20 giờ | >20 đến ≤24 giờ | >24 giờ | TỰ TÍNH: xem phép tính O2 | Giữ bốn giờ đệm cho phát sinh trước khi vượt ngân sách triển khai. |
| O3 | Chu kỳ bán trung bình | ≤12 tuần | >12 đến ≤14 tuần | >14 tuần | TỰ TÍNH: xem phép tính O3 | Trên 14 tuần là xấu hơn mức của đề, giảm thời gian còn lại để chỉnh kênh trong runway. |
| G1 | Hoàn vốn CAC + triển khai | ≤11 tháng | >11 đến ≤12 tháng | >12 tháng | TỰ TÍNH: xem phép tính G1 | Doanh nghiệp chỉ ký chắc 12 tháng, nên xanh phải có thêm một tháng đệm. |

## Phép tính TỰ TÍNH

### L1
- Phân bổ nội bộ 50% công triển khai cho đường tới biên bản đầu tiên: 24 × 50% = 12 giờ; nửa còn lại cho bàn giao và tích hợp sau đó.
- Giả định lịch phục vụ được 2,4 giờ/kỹ sư/ngày làm việc: 12 ÷ 2,4 = 5 ngày làm việc ≈ 7 ngày lịch; cho tối đa một tuần lịch nữa để khách sắp xếp họp: 7 + 7 = 14 ngày. Đo thực tế sau hai cohort, không sửa theo màu tháng đầu.

### O1
- Doanh thu một hợp đồng/tháng = 40 × 120.000 = 4.800.000 đ.
- Lãi gộp tháng tối thiểu = (35.000.000 + 12.000.000) ÷ 12 = 3.916.666⅔ đ.
- Trần AI/ghế = (4.800.000 − 3.916.666⅔) ÷ 40 = 22.083⅓ đ/ghế/tháng; dùng giá trị chưa làm tròn khi tô màu.
- Bắt đầu phòng ngừa ở 20.000 đ, còn (22.083⅓ − 20.000) × 40 ≈ 83.333 đ đệm/tháng/hợp đồng. Mốc đề 30.000 đ vượt trần, không lấy làm màu xanh.

### O2
- Đơn giá kỹ sư = 12.000.000 ÷ 24 = 500.000 đ/giờ; trần ngân sách = 12.000.000 ÷ 500.000 = 24 giờ.
- Giữ 2.000.000 đ cho phát sinh nội bộ: (12.000.000 − 2.000.000) ÷ 500.000 = 20 giờ xanh.

### O3
- Lấy mức hiện hành từ Khối 1 làm trần không được xấu đi: 14 tuần; để dành một sprint 2 tuần sửa điểm nghẽn, xanh ở 14 − 2 = 12 tuần.
- Runway 9 × 52 ÷ 12 ≈ 39 tuần; ba chu kỳ 14 tuần cần 3 × 14 = 42 tuần nên không thể trông chờ ba chu kỳ nối tiếp để học.

### G1
- Lãi gộp mốc Khối 1 = 40 × (120.000 − 30.000) = 3.600.000 đ/tháng.
- Hoàn vốn tại mốc = 47.000.000 ÷ 3.600.000 ≈ 13,06 tháng; nếu lãi gộp không dương thì không có hoàn vốn trong mô hình.
- Mốc đỏ lấy từ mục tiêu 12 tháng; mốc xanh = 12 − 1 = 11 tháng.
