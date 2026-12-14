# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả tiền theo phút đàm thoại (1.200đ/phút); nền tảng phần mềm bán vé lấy 50% doanh thu từ nhà xe mà họ giới thiệu. Hành khách không trả gì cho chúng tôi.
- Ai dùng: Hành khách gọi hotline của nhà xe là người dùng cuối hằng ngày; nhân viên nhà xe chỉ xem lại báo cáo. Người dùng cuối KHÔNG phải người trả tiền.
- Chạm người dùng cuối: Có bên trung gian là nền tảng phần mềm. Chúng tôi vẫn chạm trực tiếp người dùng cuối qua chính cuộc gọi thoại (bot nói chuyện với hành khách) và log hội thoại; nhưng việc giới thiệu nhà xe mới hoàn toàn phụ thuộc nền tảng.

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ nhà xe và bị nền tảng chia 50%, người dùng thật là hành khách gọi tới nhà xe, và chúng tôi chạm được họ trực tiếp qua cuộc gọi bot cùng log hội thoại dù nền tảng mới là bên mở cửa giới thiệu nhà xe.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Partner activation (% nhà xe được giới thiệu đã bật bot nhận cuộc gọi thật) | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện "bật bot" cho từng nhà xe; ghép báo cáo giới thiệu của nền tảng với log tổng đài. Có số thô nhưng chưa có mốc so sánh |
| Time-to-first-call (số ngày từ lúc nhà xe ký tới cuộc gọi thật đầu tiên) | Đo được hôm nay | Ngày ký ở CRM; cuộc gọi thật đầu tiên ở log tổng đài. Khối 2 có 5 nhà xe |
| Phút đàm thoại mỗi nhà xe hoạt động / tháng | Đo được hôm nay | Log tổng đài, cộng phút theo từng nhà xe (số tháng đầu, Khối 2) |
| Tỷ lệ chuyển cho người (transfer rate) | Đo được hôm nay | Log tổng đài gắn cờ "chuyển người" ÷ tổng cuộc gọi bot nhận |
| Chi phí AI mỗi phút | Đo được hôm nay | Hoá đơn nhà cung cấp (nhận giọng nói + mô hình ngôn ngữ + đọc giọng nói + tổng đài) ÷ tổng phút; Khối 1 = 380đ/phút |
| Lãi gộp sau chia | Đo được hôm nay | Doanh thu giữ lại sau chia 50% trừ chi phí AI; suy từ Khối 1 |
| Tổng phút đàm thoại / tháng | Đo được hôm nay | Log tổng đài cộng tất cả nhà xe (Khối 2: tháng này và tháng trước) |
| Concentration (tỷ trọng phút của nhà xe lớn nhất) | Chưa biết cách đo | Chưa chốt được ngưỡng "quá tập trung" là bao nhiêu; cần thêm vài chu kỳ để biết phân bố bình thường trông ra sao |
