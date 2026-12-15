# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh (tình huống giả định).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI trên Zalo OA và fanpage cho trung tâm tiếng Anh, tự trả lời học phí, lịch khai giảng, đặt lịch học thử. | Phần mềm | Chủ trung tâm, cân cùng dòng tiền phần mềm (EduManager, Zalo OA trả phí, công cụ quảng cáo) | Chatbot kịch bản giá vài trăm nghìn/tháng, gói AI của các nền tảng chat; ChatGPT 20 USD |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần: trả lời phụ huynh từ 18h đến 23h, chốt lịch học thử, chuyển ca khó cho tư vấn viên ca ngày. | Nhân sự | Chủ trung tâm (hoặc quản lý vận hành) là người ký lương ca tối | 2 tư vấn viên ca tối và cuối tuần: 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Túi nhân sự đang chi sẵn 18.000.000đ/tháng cho 2 tư vấn viên ca tối, nên chủ trung tâm so mình với một bảng lương mà họ tự kiểm được; một hoá đơn khoảng 12,2 triệu thì họ thấy rõ phần tiết kiệm. Túi phần mềm thì nhỏ, và ở đó mình bị đem ra so với chatbot vài trăm nghìn hoặc ChatGPT 20 USD, nên giá trên 5.000đ một hội thoại không đứng được.

## Lần ngược 4 bước

Cho câu đã chọn (Câu B).

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn của phụ huynh trên Zalo OA và fanpage ngoài giờ hành chính (45% trong số 3.000 cuộc/tháng rơi vào 18h–23h và cuối tuần): học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần; tin nhắn lúc tư vấn viên bận hoặc sau 23h thì chờ tới sáng hôm sau |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 2 × 9.000.000đ = 18.000.000đ/tháng lương ca tối. Thêm phần khách mất: 180 lịch học thử × 30% đăng ký × 6.000.000đ = 324 triệu doanh thu/tháng đi qua kênh này, nên mỗi phụ huynh phải chờ tới sáng là một khoản có thể mất (chưa đo được, xem Trạm 2) |
| 4. Ai duyệt khoản đó | Chủ trung tâm (giám đốc trung tâm), người ký hợp đồng lao động và bảng lương ca tối; quản lý tuyển sinh đề xuất |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi học phí, ưu đãi, lịch khai giảng | Sản phẩm nhận | Lấy từ bảng học phí và lịch học được cache trong prompt |
| Gửi bài kiểm tra trình độ đầu vào, giải thích kết quả sơ bộ | Sản phẩm nhận | Kết quả chính thức vẫn do giáo viên chấm |
| Đặt lịch học thử, nhắc lịch trước buổi học | Sản phẩm nhận | 180 lịch/tháng đặt qua trợ lý |
| Ca khó: phụ huynh khiếu nại, xin giảm học phí ngoài chính sách, con có nhu cầu đặc biệt | Vẫn để người | Nằm trong 30% ca chuyển (900 cuộc/tháng) |
| Phụ huynh muốn nói chuyện với người, gọi điện chốt đăng ký | Vẫn để người | Tư vấn viên ca ngày gọi lại sáng hôm sau (biến thể HITL A) |
| Thu tiền, xuất hoá đơn, xếp lớp chính thức | Vẫn để người | Làm trên phần mềm quản lý trung tâm, không thuộc phạm vi trợ lý |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn mà trợ lý trả lời xong, không chuyển tư vấn viên, và phụ huynh không nhắn lại cùng câu hỏi trong 24 giờ sau câu trả lời cuối.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: chủ trung tâm coi mỗi cuộc tự xong là một cuộc mà lẽ ra tư vấn viên ca tối phải trả lời. Một cuộc có 8 lượt gọi mô hình nhưng chỉ tính là 1 job |
| Đếm tự động được không? Đếm bằng gì? | Có: log hội thoại trên Zalo OA và fanpage gắn cờ "chuyển người" khi trợ lý handoff; job = cuộc kết thúc không có cờ và không có tin nhắn mới cùng chủ đề trong 24 giờ |
| Viết thành câu chặt được không? | Có: "Sau câu trả lời cuối của trợ lý, không có handoff và phụ huynh không hỏi lại trong 24 giờ" (kiểu Intercom: sau câu trả lời cuối, khách không hỏi thêm) |
