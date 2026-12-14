# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 thấp hơn mốc trên 5 điểm
- TRONG: 1 đợt đã qua hết tuần 4
- VÀ: đợt có ≥ 1.000 người đăng ký
- THÌ: Dừng chiến dịch quảng cáo đã mang đợt đó về, và gọi 10 người đã ngừng ghi biên bản để biết vì sao
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để bù số người rời

## Luật 2 · O1 ⏹
- NẾU: O1 > 64,6%
- TRONG: 30 ngày
- THÌ: Cắt gói miễn phí của đăng ký mới từ 3 xuống 2 cuộc họp mỗi tháng
- KHÔNG THÌ: Không hạ chất lượng biên bản của người đang trả tiền

## Luật 3 · L2 ⏹
- NẾU: L2 thấp hơn mốc trên 5 điểm (mốc chốt 11/01/2027)
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần ≥ 1.000 đăng ký mới
- THÌ: Đóng băng tính năng mới và sửa luồng ghi cuộc họp đầu tiên
- KHÔNG THÌ: Không mở thêm kênh quảng cáo khi người mới chưa ghi được biên bản đầu

## Luật 4 · O3
- NẾU: O3 > 39.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 200 người trả tiền
- THÌ: Giới hạn số giờ họp mỗi tháng của gói 99.000đ cho người mua mới và mở gói cao hơn cho người dùng nặng
- KHÔNG THÌ: Không bán gói không giới hạn

## Luật 5 · O2
- NẾU: O2 < 2,1%
- TRONG: 2 đợt đăng ký liên tiếp đã đủ 35 ngày
- VÀ: mỗi đợt ≥ 1.000 người
- THÌ: Đặt lại màn hình trả tiền ngay sau biên bản đầu tiên và thử trên một nửa đăng ký mới
- KHÔNG THÌ: Không giảm giá gói 99.000đ

## Guardrail

- Khi đẩy O1 xuống hoặc O2 lên bằng cách siết gói miễn phí, L2 và L1 không được thấp hơn mốc quá 3 điểm; vượt thì hoàn lại thay đổi đó, không tính là thắng.
