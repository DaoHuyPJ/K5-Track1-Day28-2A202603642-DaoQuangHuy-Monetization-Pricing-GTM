# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai, và chúng tôi chặn theo ba lớp. (1) Trợ lý chỉ trả lời học phí, ưu đãi, lịch khai giảng bằng bảng do trung tâm cung cấp (đồng bộ từ phần mềm quản lý). Câu nào không có trong bảng, như giảm giá ngoài chính sách, cam kết đầu ra hay lịch chưa công bố, thì trợ lý không tự trả lời mà chuyển tư vấn viên. (2) Trong eval chạy thử, 70% hội thoại tự xong và 30% được chuyển người; 5% hội thoại được QA nội bộ đọc lại mỗi tháng, câu sai thì sửa bảng hoặc prompt trong 48 giờ. (3) Nếu trợ lý báo sai học phí hoặc lịch, trung tâm áp dụng mức đúng trong bảng giá; chúng tôi không tính tiền hội thoại đó và gửi báo cáo sự cố. Chúng tôi chưa có số đo tỷ lệ trả lời sai trên dữ liệu thật; số này sẽ có sau pilot tháng 1 (xem bộ bằng chứng).

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Dữ liệu gồm tin nhắn của phụ huynh, tên và số điện thoại phụ huynh, tên và tuổi học sinh, lịch học thử. Chúng tôi gọi mô hình qua API thương mại với điều khoản không dùng dữ liệu API để huấn luyện, và không tự huấn luyện mô hình bằng dữ liệu của trung tâm. Log hội thoại chỉ dùng để QA và tính tiền, mặc định giữ 12 tháng; số điện thoại được che trong log QA. Trung tâm có quyền yêu cầu xoá dữ liệu một phụ huynh bất kỳ lúc nào. Còn thiếu: chưa có văn bản xử lý dữ liệu (DPA) theo Nghị định 13/2023 về bảo vệ dữ liệu cá nhân; deadline ghi trong bộ bằng chứng.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Nguồn dữ liệu gốc vẫn nằm ở Zalo OA, fanpage và phần mềm quản lý của trung tâm: lịch học thử được ghi ngược về đó ngay khi đặt, nên trung tâm không mất lead nào. Log hội thoại xuất được bất kỳ lúc nào ra file CSV từ trang quản trị. Hợp đồng sẽ cam kết báo trước 60 ngày nếu ngừng dịch vụ, giữ chức năng xuất dữ liệu trong 60 ngày đó, rồi xoá toàn bộ dữ liệu và gửi xác nhận bằng văn bản. Trợ lý tắt thì Zalo OA trở lại như cũ, tư vấn viên trả lời tay.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Containment 70% (2.100/3.000 cuộc) trên bộ chạy thử; danh sách ca chuyển: khiếu nại, xin giảm giá ngoài chính sách, muốn gặp người. Còn thiếu tỷ lệ trả lời sai trên dữ liệu thật, sẽ đo trong pilot |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder viết bản 1 trang: ai chịu khi báo sai học phí, trung tâm tắt trợ lý bằng 1 nút, kèm DPA theo Nghị định 13/2023 · deadline 15/01/2027 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư trưởng viết luật dừng: containment tuần < 55% hoặc ≥ 3 lỗi báo sai giá trong tuần thì tự chuyển 100% sang người · deadline 31/01/2027 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Tab cost/price: chi phí 1.821đ/hội thoại hoàn thành, giá 5.800đ, biên 68,6%, ngưỡng containment 54,9% so với eval 70% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư trưởng dựng dashboard theo tuần cho từng trung tâm: containment, hội thoại hoàn thành, lịch học thử, lỗi QA · deadline 28/02/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 con số ở bảng dưới, gửi chủ trung tâm ngày 1 hằng tháng |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Tin nhắn phụ huynh được trả lời ngoài giờ (18h–23h, cuối tuần) | 1.350 tin nhắn (45% của 3.000) | Trước đây những tin này chờ tới sáng hoặc cần 2 người trực ca tối |
| Lịch học thử đặt qua trợ lý | 180 lịch | Là đầu vào trực tiếp của doanh thu tuyển sinh |
| Hoá đơn tháng so với chi phí ca tối | 12.180.000đ so với 18.000.000đ, tiết kiệm 5.820.000đ | Chủ trung tâm so ngay với bảng lương |
| Ca chuyển cho tư vấn viên của trung tâm | 900 ca, gọi lại trước 9h sáng hôm sau | Biết đội mình còn phải làm bao nhiêu việc, không có ca nào bị bỏ sót |
