# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price` (đã chạy `py scripts/tom_tat.py`).

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ / hội thoại hoàn thành | cost, B40 |
| Giá sàn (3 ×) | 5.462đ / hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ / hội thoại hoàn thành (12.600.000đ / tháng, theo nhân công) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800đ / hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% containment | price, B34 |
| Eval hiện tại | 70% containment | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Bốn lớp một tháng (tab `cost`): API 2.012.400đ (B32, tính trên 3.000 cuộc thử, vì cuộc hỏng vẫn tốn tiền mô hình) · Retry 8% = 160.992đ (B33) · Hạ tầng 1.200.000đ (B34) · HITL QA nội bộ 450.000đ (B35: 150 cuộc × 3 phút × 60.000đ/giờ). Nếu chia nhầm cho 3.000 cuộc thử thì chi phí mỗi job thấp hơn thực tế 30% (B41).

## Biến thể HITL

- Chọn: A
- Lý do (một câu): 900 ca chuyển người là phụ huynh "nóng" muốn nói chuyện với người, nên trung tâm muốn tư vấn viên ca ngày của họ tự gọi lại và tự chốt; vì vậy chi phí 5.400.000đ/tháng cho phần chuyển người (cost B36) nằm ở trung tâm, startup chỉ chịu QA nội bộ 450.000đ. Nếu chọn B (trọn gói), tổng chi phí lên 9.223.392đ, mỗi job 4.392đ, và phải bán từ 10.980đ/hội thoại mới giữ được biên 60% (nháp `cost` H31–H32, `price` H25), tức vượt trần 6.000đ.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9,0–12,6 triệu/tháng (50–70% của 18 triệu lương 2 tư vấn viên); theo giá trị ra 32,4–81 triệu/tháng (10–25% của 324 triệu học phí từ lịch học thử), chênh khoảng 6,4 lần. Chọn nhân công vì chủ trung tâm tự kiểm được ngay bằng bảng lương ca tối; con số 324 triệu thì cần chứng minh attribution (đăng ký nhờ trợ lý hay nhờ quảng cáo), điều mình chưa làm được (Trạm 2). Trần mỗi đơn vị là 12,6 triệu ÷ 2.100 = 6.000đ. Hành lang sàn 5.462đ đến trần 6.000đ khá hẹp (sàn bằng 91% trần), nên mình chọn 5.800đ: hoá đơn 12,18 triệu/tháng, tức khách tiết kiệm 5,8 triệu so với 2 tư vấn viên.

## Ngưỡng sống còn

- Một câu: Với biến thể A, chi phí một tháng cố định 3.823.392đ, còn doanh thu = 5.800đ × 3.000 × containment, nên biên ≥ 60% khi containment ≥ 3.823.392 ÷ (40% × 5.800 × 3.000) = 54,9%; eval hiện tại là 70%, dư 15,1 điểm. Biên ở containment 50%/60%/70%/80%/90% lần lượt là 56,1% / 63,4% / 68,6% / 72,5% / 75,6% (nháp `price` G18–H23). Containment tụt 10 điểm (về 60%) thì biên còn 63,4%, vẫn sống. Biến làm gãy mô hình thật ra là việc đổi sang biến thể B, nên không nhận phần chuyển người khi chưa tăng giá.
