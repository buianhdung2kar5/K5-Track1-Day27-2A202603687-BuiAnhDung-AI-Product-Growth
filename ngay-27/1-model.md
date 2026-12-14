# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự bỏ tiền mua gói 99.000đ/tháng; không có doanh nghiệp hay đối tác nào trả thay.
- Ai dùng: Chính cá nhân đó ghi biên bản cuộc họp của mình; ngoài người trả tiền còn có người dùng gói miễn phí (3 cuộc họp/tháng).
- Chạm người dùng cuối: Không có trung gian; người dùng tự cài app Keeply, có tài khoản và để lại sự kiện sử dụng trực tiếp trong app.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ từng cá nhân tự trả 99.000đ mỗi tháng, người trả cũng là người dùng, và chúng tôi chạm họ trực tiếp qua app mà không qua trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

Danh sách dưới đây là bộ chỉ số B2C thường dùng, **chưa đối chiếu với slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27**.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Đăng ký mới | Đo được hôm nay | Bảng tài khoản của app |
| Kích hoạt ngày đầu | Đo được hôm nay | Bảng sự kiện của app (sự kiện ghi xong biên bản) |
| Giữ chân theo đợt (tuần 4) | Đo được hôm nay | Bảng sự kiện của app, nhóm theo tuần đăng ký |
| Chuyển đổi miễn phí sang trả tiền | Đo được hôm nay | Cổng thanh toán nối với bảng tài khoản |
| Rời bỏ người trả tiền hằng tháng | Chưa đo được, làm được trong 2 tuần | Cần xuất báo cáo gia hạn và huỷ từ cổng thanh toán; số ổn định cần ít nhất một chu kỳ tính phí |
| Chi phí AI trên mỗi người dùng | Chưa đo được, làm được trong 2 tuần | Cần gắn mã tài khoản vào mỗi lần gọi mô hình; Khối 1 mới chỉ có số trung bình |
| CAC | Đo được hôm nay | Trình quản lý quảng cáo chia số người trả tiền mới |
| Hoàn vốn CAC | Đo được hôm nay | CAC và giá, chi phí AI ở Khối 1 |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần tỷ lệ rời bỏ người trả tiền để ước lượng LTV |
| Mức sẵn lòng giới thiệu cho bạn bè | Chưa biết cách đo | Chưa có cơ chế mời bạn, chưa biết gắn nguồn giới thiệu vào đăng ký thế nào |
