# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được").

- Sản phẩm: Tổng đài AI đặt vé (voice AI qua nền tảng phần mềm nhà xe)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Partner activation · hiện 36% (5/14 nhà xe) · XÁM (chưa commit mốc, mới 1 chu kỳ giới thiệu)

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Partner activation | 36% (5/14 nhà xe bật bot) | chưa có mốc | TỰ ĐO | G2 · trễ 4–8 tuần | XÁM |
| BÁO SỚM | L2 | Time-to-first-call | 34 ngày (trung vị 9·21·34·58·75) | chưa có mốc | TỰ ĐO | O1 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O1 | Phút đàm thoại / nhà xe / tháng | 13.200 phút (66.000 ÷ 5) | chưa có mốc | TỰ ĐO | G2 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ chuyển cho người | 31% | chưa có mốc | TỰ ĐO | G2 · trễ 4–8 tuần | XÁM |
| VẬN HÀNH | O3 | Chi phí AI mỗi phút | 380đ/phút (Khối 1) | ≤340 / 341–360 / >360đ | TỰ TÍNH O3 | G1 · trễ 2–4 tuần | ĐỎ |
| KẾT QUẢ | G1 | Lãi gộp sau chia % | 36,7% ((600−380)÷600) | ≥43% / 40–43% / <40% | TỰ TÍNH G1 | — | ĐỎ |
| KẾT QUẢ | G2 | Tổng phút đàm thoại / tháng | 66.000 phút (tháng trước 38.000) | chưa có mốc | TỰ ĐO | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. NẾU chi phí AI/phút (O3) > 360đ TRONG 2 tuần liên tiếp THÌ giới hạn nhánh tốn token và đóng băng bật bot nhà xe gọi nhiều KHÔNG THÌ không ký thêm nhà xe để pha loãng chi phí ⏹
2. NẾU lãi gộp sau chia (G1) < 40% TRONG 1 tháng VÀ ≥ 20.000 phút THÌ đàm phán lại giá/phút hoặc tỷ lệ chia 50% KHÔNG THÌ không hạ chất lượng mô hình làm tăng chuyển người
3. NẾU transfer rate (O2) > 30% TRONG 2 tuần VÀ ≥ 500 cuộc gọi THÌ dừng mở bot cho nhà xe mới và sửa kịch bản KHÔNG THÌ không ký thêm nhà xe khi bot còn đẩy 1/3 cuộc sang người ⏹
4. NẾU time-to-first-call (L2) > 30 ngày TRÊN 1 nhà xe đã ký THÌ gọi nhà xe và nền tảng gỡ vướng tích hợp trong tuần KHÔNG THÌ không tính nhà xe đó là đối tác hoạt động
5. NẾU partner activation (L1) < 50% TRONG 2 chu kỳ giới thiệu THÌ dừng mở rộng danh sách giới thiệu và làm lại onboarding KHÔNG THÌ không xin nền tảng giới thiệu thêm để che tỷ lệ thấp ⏹

- GUARDRAIL: Khi cắt hoặc hạ mô hình để đẩy O3 xuống, tỷ lệ chuyển người O2 không được vượt 30%; vượt thì lần cắt đó không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 — chi phí AI 380đ/phút vượt ngưỡng 360đ suốt tháng đầu (O3 ĐỎ), đủ điều kiện NẾU/TRONG, và là gốc kéo lãi gộp G1 xuống 36,7% < 40%.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại, và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 Partner activation | ≥ 40% nhà xe được giới thiệu bật bot | Log bật bot ghép báo cáo giới thiệu của nền tảng | FIX quy trình onboarding với nền tảng (một lần) |
| Ngày 60 | O2 Tỷ lệ chuyển người | ≤ 25% | Log tổng đài gắn cờ chuyển người | PIVOT kịch bản, thu hẹp use-case bot nhận |
| Ngày 90 | G1 Lãi gộp sau chia | ≥ 40% | Bảng chi phí AI ghép doanh thu sau chia | KILL mô hình chia 50/50 hiện tại, đổi cách hợp tác |

- KILL CRITERIA: Nếu đến 31/03/2027 lãi gộp sau chia vẫn < 40% và tỷ lệ chuyển người vẫn > 30% sau 2 lần sửa kịch bản thì dừng sản phẩm.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Partner activation | Gắn sự kiện "bật bot" cho từng nhà xe và ghép báo cáo giới thiệu của nền tảng để có đủ 2 chu kỳ so sánh | 14/02/2027 |
| L2 · Time-to-first-call | Thu thêm nhà xe ký mới để có phân bố ngày tích hợp đủ lớn, không chỉ 5 điểm | 14/02/2027 |
| O1 · Phút đàm thoại / nhà xe | Đo thêm một chu kỳ để biết mức dùng tự nhiên ổn định, tách nhà xe lớn khỏi phần còn lại | 14/02/2027 |
| O2 · Tỷ lệ chuyển người | Phân loại lý do chuyển người và lập baseline containment riêng cho giọng nói tiếng Việt | 14/02/2027 |
| G2 · Tổng phút đàm thoại / tháng | Có thêm một tháng số thật để chốt mốc tăng trưởng nào là xanh, vàng, đỏ | 14/02/2027 |
