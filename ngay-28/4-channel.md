# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Có hai người cùng đau: phụ huynh (người dùng) và chủ trung tâm (người trả tiền). Kênh bán nhắm vào chủ trung tâm.

| Phần | Của bạn |
|---|---|
| Mấy giờ | 21h–22h tối ngày thường, và sáng thứ Hai khi mở ca |
| Khách đang làm gì | Phụ huynh vừa cho con đi ngủ, cầm điện thoại nhắn Zalo OA hỏi học phí và lịch học thử, rồi không ai trả lời. Sáng thứ Hai, chủ trung tâm mở phần mềm quản lý xem báo cáo tuyển sinh tuần, thấy hàng chục tin nhắn tối qua chưa trả lời và lịch học thử thấp hơn số lead |
| Đang nhìn vào app, kênh nào | Phụ huynh: Zalo OA hoặc Messenger của trung tâm trên điện thoại. Chủ trung tâm: màn hình báo cáo tuyển sinh của EduManager trên máy tính |

## Điểm nhúng

- Sản phẩm nằm ở: Ngay trong Zalo OA và fanpage Messenger của chính trung tâm (phụ huynh không phải cài gì), và được bật bằng một tích hợp trong EduManager: chủ trung tâm bấm "Bật trợ lý buổi tối" ngay tại màn hình báo cáo tuyển sinh; bảng học phí và lịch khai giảng đồng bộ thẳng từ EduManager, lịch học thử ghi ngược về EduManager.

## Tiền nuôi kênh

Chép từ tab `channel`.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.180.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 468,5 USD | channel, B14 |
| Ngân sách CAC | 100.279.296đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,0 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 55,2% | channel, B18 |

- Kết luận vùng chết: 468,5 USD/tháng nằm trong vùng chết (50–1.000 USD). Khách quá lớn để tự đăng ký kiểu PLG (hoá đơn 12 triệu/tháng, phải kết nối Zalo OA, nạp bảng học phí, chủ trung tâm phải duyệt), nhưng quá nhỏ để nuôi một đội bán hàng. Trên giấy, ngân sách CAC gấp 4,0 lần 25 triệu, hoàn vốn trong khoảng 3 tháng (nháp `channel` H14). Có điều con số đó giả định khách ở đủ 12 tháng và một người bán chỉ chốt được vài trung tâm mỗi tháng, mà mỗi trung tâm phải ứng trước 25 triệu tiền mặt. Vì vậy sales-led chỉ dùng cho tháng 1 để học, không dùng để nhân rộng.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: EduManager có sẵn 1.200 trung tâm đang dùng, và chủ trung tâm nhìn vào EduManager đúng lúc đau (báo cáo tuyển sinh sáng thứ Hai). Mình trả 30% doanh thu, tức 3.654.000đ/tháng mỗi trung tâm, chỉ khi trung tâm đã trả tiền, nên không phải ứng trước 25 triệu cho mỗi khách. Cái giá: biên còn 55,2%, dưới mục tiêu 60%; 12 tháng chia 43,8 triệu (nháp H13), nhiều hơn 25 triệu của người đi bán. Vì vậy mục tiêu đàm phán là 20% (biên 60,8%, nháp H16), hoặc 30% trong 12 tháng đầu rồi giảm.
- Tên công ty đối tác: EduManager (tên giả trong Đề bài A)
- Đối tác được gì ngoài hoa hồng: một tính năng AI để giữ chân 1.200 khách và bán gói cao hơn mà họ không phải tự xây; dữ liệu lịch học thử ghi ngược vào EduManager làm báo cáo tuyển sinh của họ "có số" hơn; có lý do để chủ trung tâm mở EduManager mỗi sáng.
- Nếu họ bỏ mình ngày mai, họ mất gì: mất khoản 30% doanh thu định kỳ (khoảng 3,65 triệu/tháng mỗi trung tâm đã bật), mất tính năng mà khách đang dùng mỗi tối, và các trung tâm đã quen trợ lý có thể chuyển sang phần mềm quản lý khác có tính năng này. Đây là điểm yếu: tháng đầu họ mất ít, nên phải có khách đã bật trước khi đàm phán.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 5 trung tâm dùng EduManager chạy thử miễn phí 30 ngày; ít nhất 3 trung tâm đồng ý trả 5.800đ/hội thoại từ tháng 2 | Founder (CEO) tự đi gặp chủ trung tâm, kỹ sư trưởng tự cấu hình | Đo containment thật từng trung tâm (mục tiêu ≥ 70%, ngưỡng 54,9%), % tin nhắn rơi vào 18h–23h, số lịch học thử ngoài giờ; ghi lại 10 câu trung tâm hỏi trước khi ký. Song song, trong 2 tuần đầu: xin EduManager gửi giới thiệu tới 50 trung tâm, cần ≥ 5 cuộc demo, nếu không đạt thì kế hoạch partner-led sai |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Ký thoả thuận với EduManager (mục tiêu 20%); 300 trung tâm thấy nút "Bật trợ lý buổi tối", 30 trung tâm trả tiền vào cuối tháng 3 | Founder (đàm phán, quan hệ với EduManager); 1 người customer success onboard | Cơ chế: nút bật trong EduManager và mẫu email EduManager gửi khách. Đèn báo sớm (Day 27): tỷ lệ bật → trả tiền ≥ 10%, containment theo tuần ≥ 65%, thời gian onboard ≤ 2 ngày, churn tháng ≤ 5% |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Mở rộng tới 1.200 trung tâm của EduManager khi ≥ 30 trung tâm trả tiền và churn ≤ 5% trong 2 tháng liền | CEO | Chỉ sau khi thắng ngách trung tâm tiếng Anh trên EduManager mới xét ngách khác (trung tâm toán, kỹ năng) hoặc đối tác thứ hai; không mở kênh mới trước điều kiện này |
