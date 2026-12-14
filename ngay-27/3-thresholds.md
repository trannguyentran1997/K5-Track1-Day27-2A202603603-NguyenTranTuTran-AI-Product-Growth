# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Partner activation | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Kênh giới thiệu còn quá mới, không có benchmark đáng tin cho đúng mô hình này nên tôi chọn đo thật thay vì bịa một con số ngành |
| L2 | Time-to-first-call | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Thời gian tích hợp phụ thuộc nền tảng và từng nhà xe nên phải đo phân bố thật trước khi dám chốt mức xanh vàng đỏ |
| O1 | Phút đàm thoại / nhà xe / tháng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Mức dùng tự nhiên của hotline nhà xe chưa biết, nên tôi đo hai chu kỳ rồi mới đặt ngưỡng thay vì đoán |
| O2 | Tỷ lệ chuyển cho người | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Chưa có baseline containment cho giọng nói tiếng Việt của chính bot nên lấy mốc công bố bên ngoài sẽ sai lệch |
| O3 | Chi phí AI mỗi phút | ≤ 340đ/phút | 341–360đ/phút | > 360đ/phút | TỰ TÍNH: xem phép tính O3 | Trên 360đ thì lãi gộp sau chia rơi xuống dưới mục tiêu 40% của công ty, nên đây là trần cứng chứ không phải con số tròn |
| G1 | Lãi gộp sau chia % | ≥ 43% | 40–43% | < 40% | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty trong Khối 1 là lãi gộp sau chia tối thiểu 40%, dưới mức đó mỗi phút bán ra càng nhiều càng lỗ |
| G2 | Tổng phút đàm thoại / tháng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Mới một tháng có số thật nên chưa đủ dữ liệu để chốt mức tăng trưởng nào là xanh, cần thêm một chu kỳ nữa |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O3

Suy ngược từ mục tiêu "lãi gộp sau chia ≥ 40%" trong Khối 1, hỏi: chi phí AI mỗi phút tối đa là bao nhiêu?

- Doanh thu giữ lại mỗi phút = 1.200 × 50% = 600 (đồng, sau khi chia nền tảng 50%).
- Muốn lãi gộp ≥ 40% ⇒ chi phí AI ≤ doanh thu giữ lại × (1 − 40%).
- Chi phí AI tối đa = 600 × (1 − 0,40) = 600 × 0,60 = 360 (đồng/phút).
- Vậy đặt Đỏ > 360; Vàng 341–360 (ứng với lãi gộp 40–43%); Xanh ≤ 340 (lãi gộp ≥ 43,3%).
- Đối chiếu Khối 1: chi phí AI hiện là 380 > 360 ⇒ đã vượt trần.

### G1

Tính lãi gộp sau chia hiện tại từ Khối 1 để đặt mức xanh / vàng / đỏ quanh mục tiêu 40%.

- Doanh thu giữ lại mỗi phút = 1.200 × 50% = 600 (đồng).
- Lãi gộp mỗi phút = 600 − 380 = 220 (đồng).
- Lãi gộp sau chia = 220 ÷ 600 ≈ 0,367 = 36,7%.
- Mục tiêu công ty ≥ 40% ⇒ đặt Đỏ < 40%; Vàng 40–43% (vừa chạm mục tiêu, chưa an toàn); Xanh ≥ 43%.
- Hiện 36,7% < 40% ⇒ đang Đỏ, đúng như kỳ vọng khi chi phí AI còn 380đ.
