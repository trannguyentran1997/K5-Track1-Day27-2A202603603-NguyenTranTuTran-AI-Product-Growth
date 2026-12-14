# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · O3 ⏹
- NẾU: Chi phí AI mỗi phút (O3) > 360đ/phút
- TRONG: 2 tuần liên tiếp
- THÌ: Giới hạn ngay nhánh tốn token (rút ngắn prompt, tắt mô hình đắt cho câu hỏi đơn giản, bật cache câu lặp) và đóng băng việc bật bot cho nhà xe gọi nhiều cho tới khi chi phí về dưới 360đ
- KHÔNG THÌ: Không ký thêm nhà xe mới để tăng tổng phút nhằm "pha loãng" chi phí AI đang vượt trần

## Luật 2 · G1
- NẾU: Lãi gộp sau chia (G1) < 40%
- TRONG: 1 tháng
- VÀ: tổng phút tháng đó ≥ 20.000 phút (đủ lớn để không phải nhiễu)
- THÌ: Đàm phán lại giá mỗi phút với nhà xe hoặc tỷ lệ chia 50% với nền tảng, kèm phương án giảm chi phí AI mỗi phút
- KHÔNG THÌ: Không hạ chất lượng mô hình để cắt chi phí nếu việc đó làm tỷ lệ chuyển người tăng lên

## Luật 3 · O2 ⏹
- NẾU: Tỷ lệ chuyển cho người (O2) > 30%
- TRONG: 2 tuần liên tiếp
- VÀ: mẫu ≥ 500 cuộc gọi trong kỳ
- THÌ: Dừng mở bot cho nhà xe mới và dồn người sửa kịch bản hội thoại cho các ca chuyển người nhiều nhất
- KHÔNG THÌ: Không ký thêm nhà xe mới khi bot còn đẩy hơn một phần ba số cuộc gọi sang nhân viên

## Luật 4 · L2
- NẾU: Time-to-first-call (L2) > 30 ngày
- TRÊN: 1 nhà xe đã ký bất kỳ (xét từng nhà xe)
- THÌ: Gọi trực tiếp nhà xe và người phụ trách bên nền tảng trong tuần để gỡ vướng tích hợp, chốt ngày bật bot
- KHÔNG THÌ: Không tính nhà xe đó vào danh sách "đối tác hoạt động" khi báo cáo cho nền tảng và nội bộ

## Luật 5 · L1 ⏹
- NẾU: Partner activation (L1) < 50%
- TRONG: 2 chu kỳ giới thiệu liên tiếp
- THÌ: Dừng mở rộng danh sách giới thiệu và làm lại quy trình onboarding cùng nền tảng (mẫu hợp đồng, checklist tích hợp, người gỡ vướng)
- KHÔNG THÌ: Không xin nền tảng giới thiệu thêm nhà xe mới để che tỷ lệ activate thấp bằng mẫu số lớn hơn

## Guardrail

- Khi đẩy chi phí AI mỗi phút (O3) xuống bằng cách cắt hoặc hạ mô hình, tỷ lệ chuyển cho người (O2) không được vượt 30%; nếu O2 vượt 30% thì lần cắt chi phí đó không được tính là thắng và phải hoàn lại cấu hình cũ.
