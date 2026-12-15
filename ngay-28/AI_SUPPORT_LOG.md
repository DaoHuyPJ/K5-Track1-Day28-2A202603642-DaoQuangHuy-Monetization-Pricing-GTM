# Nhật ký hỗ trợ AI

Công cụ: Claude (Claude Code), ngày 15/12/2026. Mọi con số AI đưa ra đã đối chiếu bằng công thức trong `3-cost-price.xlsx` (vùng nháp từ cột G).

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Value metric · tra 2 sản phẩm thật (Intercom, Tidio, Zendesk) | Intercom Fin 0,99 USD/outcome; Zendesk AR 1,50 USD (cam kết) / 2,00 USD (trả theo lượt); Tidio tính theo gói "AI + human conversations", không thấy giá riêng của Lyro | Một phần | Giữ Intercom và Zendesk vì trang giá ghi rõ đơn vị. Bỏ Tidio vì không xác nhận được giá Lyro, ghi vào bảng là đoán |
| Value metric · nên bán theo lịch học thử hoặc theo đăng ký khóa (outcome) | Outcome sát giá trị hơn (324 triệu/tháng) | Từ chối | Attribution mới ở mức trung bình: chưa chứng minh được phụ huynh đăng ký nhờ trợ lý. Giữ "hội thoại hoàn thành", để outcome làm hướng sau 6 tháng |
| CFO stress test · mẫu số | Phải chia tổng chi phí cho 2.100 cuộc hoàn thành, không phải 3.000 cuộc thử | Chấp nhận | Đúng: 1.821đ so với 1.274đ, chia cho job thử thấp hơn thực tế 30% (cost B41) |
| CFO stress test · token math | Không cache 0,0500 USD, có cache 0,0258 USD, tiết kiệm 48,4% | Chấp nhận | Đã tự viết lại công thức ở cost B19–B21 và ra cùng số |
| CFO stress test · ngưỡng sống còn | containment ≥ 3.823.392 ÷ (0,4 × 5.800 × 3.000) = 54,9%; biên ở 50/60/70/80/90% là 56/63/69/73/76% | Chấp nhận | Đã kiểm bằng price B34 và bảng nháp G18–H23, khớp |
| CFO stress test · chi phí bị thiếu | Nên thêm chi phí chạy eval định kỳ và lưu trữ log tăng dần | Một phần | Lưu log đã nằm trong hạ tầng 1,2 triệu theo đề; chi phí eval định kỳ chưa có số nên chưa đưa vào, ghi là rủi ro, sẽ đo sau pilot |
| CFO stress test · nên chọn biến thể HITL B (trọn gói) để bán được giá cao hơn | Bán trọn gói thì khách trả nhiều hơn | Từ chối | Biến thể B: chi phí 4.392đ/job, cần giá ≥ 10.980đ để giữ biên 60%, vượt trần 6.000đ (nháp price H25) |
| GTM · ngân sách CAC gấp 4 lần nên chọn Sales-led | Sales-led hoàn vốn khoảng 3 tháng | Từ chối | 468,5 USD/tháng nằm trong vùng chết; mỗi khách phải ứng trước 25 triệu và một người bán chốt được ít trung tâm. Chọn Partner-led qua EduManager nhưng đàm phán 20% vì 30% kéo biên xuống 55,2% |
