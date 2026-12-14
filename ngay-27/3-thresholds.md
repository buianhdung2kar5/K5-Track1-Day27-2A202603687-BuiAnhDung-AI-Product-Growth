# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Số gốc từ Khối 1: giá 99.000đ · chi phí AI người trả tiền 28.000đ (10% dùng nặng nhất 85.000đ) · người miễn phí 2.500đ · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3, hoàn vốn ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần 4 theo đợt | thấp hơn mốc không quá 3 điểm | thấp hơn mốc trên 3 đến 5 điểm | thấp hơn mốc trên 5 điểm | TỰ ĐO: mốc là trung bình W4 của 2 đợt gần nhất không chạy chiến dịch lớn, chốt ngày 14/12/2026 | Với đợt 1.000 người, chênh lệch dưới khoảng 4 điểm giữa hai đợt còn có thể là nhiễu nên chỉ báo đỏ khi vượt 5 điểm |
| L2 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Không có số ngành đúng định nghĩa này và Khối 1 không cho phép suy ra mức kích hoạt |
| O1 | Chi phí AI trên doanh thu | ≤ 29,3% | trên 29,3% đến 64,6% | > 64,6% | TỰ TÍNH: xem phép tính O1 | Trên mức xanh thì trượt hoàn vốn 6 tháng, trên mức đỏ thì một năm vẫn chưa thu lại CAC |
| O2 | Chuyển đổi miễn phí sang trả tiền 35 ngày | ≥ 4,2% | 2,1% đến dưới 4,2% | < 2,1% | NGÀNH: RevenueCat State of Subscription Apps 2026, trung vị Day-35 của app freemium 2,1% · kiểm tra 14/12/2026 | Keeply là freemium nên dưới trung vị là đỏ, còn xanh đặt gấp đôi trung vị theo quy ước của đội vì chưa xác minh được tứ phân vị trên |
| O3 | Chi phí AI trung bình mỗi người trả tiền | ≤ 29.000đ | trên 29.000đ đến 39.000đ | > 39.000đ | TỰ TÍNH: xem phép tính O3 | Qua 29.000đ là hoàn vốn quá 6 tháng và qua 39.000đ là quá 7 tháng |
| G1 | Rời bỏ người trả tiền hằng tháng | ≤ 5,6% | trên 5,6% đến 8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 | Mức xanh giữ LTV/CAC từ 3 trở lên, qua mức đỏ thì LTV/CAC xuống dưới 2 |
| G2 | Hoàn vốn CAC | ≤ 6 tháng | trên 6 đến 12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty ở Khối 1 và quá 12 tháng là tiền quảng cáo bị giữ hơn một năm |

## Phép tính TỰ TÍNH

### O1

- Lãi tối thiểu mỗi người trả tiền để hoàn vốn 6 tháng = 420.000 ÷ 6 = 70.000đ
- Chi phí AI tối đa (gồm cả phần gánh người miễn phí) = 99.000 − 70.000 = 29.000đ
- Ngưỡng xanh = 29.000 ÷ 99.000 ≈ 29,3%
- Lãi tối thiểu để hoàn vốn 12 tháng = 420.000 ÷ 12 = 35.000đ
- Ngưỡng đỏ = (99.000 − 35.000) ÷ 99.000 ≈ 64,6%

### O3

- Lãi mỗi người trả tiền hôm nay = 99.000 − 28.000 = 71.000đ
- Ngưỡng xanh: chi phí ≤ 99.000 − 420.000 ÷ 6 = 29.000đ
- Ngưỡng đỏ: chi phí > 99.000 − 420.000 ÷ 7 = 39.000đ
- Kiểm độ nhạy: 9 người thường còn lại dùng (28.000 − 0,1 × 85.000) ÷ 0,9 ≈ 21.667đ, nên tỷ lệ dùng nặng chỉ cần lên (29.000 − 21.667) ÷ (85.000 − 21.667) ≈ 11,6% là hết xanh

### G1

- Lãi mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- LTV cần cho LTV/CAC = 3: 3 × 420.000 = 1.260.000đ
- Rời bỏ tối đa = 71.000 ÷ 1.260.000 ≈ 5,6%
- Rời bỏ ứng với LTV/CAC = 2: 71.000 ÷ (2 × 420.000) ≈ 8,5%

### G2

- Hoàn vốn hôm nay, chưa tính người miễn phí = 420.000 ÷ 71.000 ≈ 5,9 tháng
- Ngưỡng xanh: ≤ 6 tháng ứng với lãi mỗi người trả tiền ≥ 420.000 ÷ 6 = 70.000đ
- Ngưỡng đỏ: > 12 tháng ứng với lãi mỗi người trả tiền < 420.000 ÷ 12 = 35.000đ
