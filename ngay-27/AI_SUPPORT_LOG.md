# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code. **AI gợi ý và soạn nháp Trạm 1–5 và README; tôi chọn bài A và phản hồi theo bảng dưới.** AI đã đọc Khối 2 (lúc phân tích repo) **trước khi** đặt ngưỡng, nên thứ tự commit không chứng minh được ngưỡng đặt trong lúc chưa biết số.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A | Tôi | Tự chọn trong bốn bài |
| Câu chốt loại | AI gợi ý, tôi làm | Đối chiếu ba câu hỏi: ai trả tiền, ai dùng, có chạm người dùng cuối không |
| Bảng bộ chỉ số | AI soạn | Danh sách chỉ số chưa đối chiếu với deck Day 27 (máy không có deck) |
| Chọn 7 chỉ số, viết thẻ đèn | AI gợi ý, tôi làm | Script kiểm hình thức |
| Phép tính ngưỡng O1, O3, G1, G2 | AI tính | AI tính lại bằng Python từ Khối 1; tôi chưa bấm máy lại |
| Benchmark O2 (freemium Day-35 trung vị 2,1%) | AI tra, tôi xác nhận | AI đối chiếu câu trích nguyên văn trên trang RevenueCat ngày 14/12/2026; tôi xác nhận |
| Ngưỡng xanh O2 | AI đề xuất, tôi duyệt | Loại con số tứ phân vị trên 4,5% vì chỉ thấy trong bản tóm tắt, thay bằng quy ước gấp đôi trung vị |
| Mốc và biên 3 / 5 điểm của L1 | AI đề xuất | Ước lượng nhiễu với đợt 1.000 người (khoảng 4 điểm); mốc lấy từ đợt 1 và 2 của Khối 2 |
| 5 luật | AI đề xuất, tôi sửa | Script kiểm đủ vế |
| Guardrail, 3 cổng, kill criteria, tô màu | AI soạn | Script kiểm hình thức và thứ tự commit |

Đọc thêm nguồn: https://www.revenuecat.com/state-of-subscription-apps
