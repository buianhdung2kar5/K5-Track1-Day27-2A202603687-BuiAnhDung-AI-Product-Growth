# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần 4 theo đợt · hiện 20% (mốc 35,5%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần 4 | Đợt 3: 20%; mốc (37+34)÷2 = 35,5%; kém 15,5 điểm | ≤3 / 3–5 / >5 điểm dưới mốc | TỰ ĐO | G1 | ĐỎ |
| BÁO SỚM | L2 | Kích hoạt ngày đầu | 4.080÷12.000 = 34%, chưa có mốc | chưa có mốc | TỰ ĐO | L1 | XÁM |
| VẬN HÀNH | O1 | Chi phí AI trên doanh thu | (610×28.000 + 9.000×2.500) ÷ (610×99.000) = 39,58÷60,39 ≈ 65,5% | ≤29,3 / 29,3–64,6 / >64,6% | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O2 | Chuyển đổi trả tiền 35 ngày | 5,1% (coi "dùng thử" là người dùng gói miễn phí) | ≥4,2 / 2,1–4,2 / <2,1% | NGÀNH | G2 | XANH |
| VẬN HÀNH | O3 | Chi phí AI mỗi người trả tiền | Khối 2 không có chi phí AI tháng này | ≤29 / 29–39 / >39 nghìn đồng | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Rời bỏ người trả tiền | Khối 2 không có số huỷ | ≤5,6 / 5,6–8,5 / >8,5% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC | 420.000 ÷ ((60,39tr − 39,58tr) ÷ 610) = 420.000÷34.115 ≈ 12,3 tháng | ≤6 / 6–12 / >12 tháng | TỰ TÍNH | | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 thấp hơn mốc trên 5 điểm TRONG 1 đợt đủ tuần 4 VÀ đợt ≥ 1.000 người THÌ dừng chiến dịch mang đợt đó về, gọi 10 người đã ngừng KHÔNG THÌ không đổ thêm quảng cáo để bù.
2. ⏹ NẾU O1 > 64,6% TRONG 30 ngày THÌ cắt gói miễn phí của đăng ký mới từ 3 xuống 2 cuộc KHÔNG THÌ không hạ chất lượng cho người trả tiền.
3. ⏹ NẾU L2 thấp hơn mốc trên 5 điểm TRONG 2 tuần VÀ ≥ 1.000 đăng ký mỗi tuần THÌ đóng băng tính năng mới, sửa luồng ghi cuộc họp đầu KHÔNG THÌ không mở thêm kênh quảng cáo.
4. NẾU O3 > 39.000đ TRONG 2 tuần VÀ ≥ 200 người trả tiền THÌ giới hạn giờ họp của người mua mới, mở gói cao hơn KHÔNG THÌ không bán gói không giới hạn.
5. NẾU O2 < 2,1% TRONG 2 đợt đủ 35 ngày VÀ mỗi đợt ≥ 1.000 người THÌ đặt lại màn hình trả tiền, thử trên nửa đăng ký mới KHÔNG THÌ không giảm giá.

- GUARDRAIL: Khi siết gói miễn phí để đẩy O1 xuống hoặc O2 lên, L1 và L2 không được thấp hơn mốc quá 3 điểm.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì W4 đợt 3 là 20%, thấp hơn mốc 35,5% tới 15,5 điểm (ngưỡng 5), đợt đã đủ tuần 4; giả định đợt ≥ 1.000 người vì Khối 2 không ghi cỡ từng đợt.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 của đợt đăng ký 07/12–13/12 (hết tuần 4 ngày 10/01/2027), tách theo kênh | ít nhất một kênh đạt W4 ≥ 30,5% | Bảng giữ chân theo đợt và kênh | FIX: nhắm lại quảng cáo và sửa luồng ghi đầu tiên |
| Ngày 60 | O1 | ≤ 64,6% trong 30 ngày | Hoá đơn nhà cung cấp mô hình và báo cáo cổng thanh toán | PIVOT: thay gói miễn phí hằng tháng bằng dùng thử có hạn |
| Ngày 90 | G1 | ≤ 8,5% mỗi tháng | Báo cáo gia hạn và huỷ từ cổng thanh toán | KILL: tắt quảng cáo trả tiền cho gói cá nhân |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 G2 vẫn trên 12 tháng thì dừng toàn bộ quảng cáo trả tiền và ngừng đầu tư thêm vào gói B2C của Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Kích hoạt ngày đầu | Mốc từ 2 chu kỳ đo | 11/01/2027 |
| O3 · Chi phí AI mỗi người trả tiền | Gắn mã tài khoản vào mỗi lần gọi mô hình | 28/12/2026 |
| G1 · Rời bỏ người trả tiền | Xuất báo cáo gia hạn và huỷ, đủ một chu kỳ tính phí | 31/01/2027 |
