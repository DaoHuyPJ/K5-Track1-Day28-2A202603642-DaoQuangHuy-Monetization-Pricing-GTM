# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Việc "trả lời xong một hội thoại" thì đo được 100% bằng log (có hay không có cờ chuyển người). Nhưng kết quả kinh doanh "phụ huynh đăng ký khóa" thì chưa quy được cho trợ lý: 180 lịch học thử đi qua trợ lý, còn quyết định đăng ký phụ thuộc vào giáo viên dạy thử, quảng cáo, học phí |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Eval và chạy thử của đề: containment 70%, nghĩa là 2.100/3.000 cuộc tự xong; 900 cuộc (30%) vẫn cần tư vấn viên. QA nội bộ đọc lại 5% hội thoại |

## Hai sản phẩm thật để so

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | AI agent trả lời tin nhắn khách hàng, chuyển người khi không trả lời được | Outcome (một cuộc được giải quyết; tối đa 1 lần mỗi hội thoại; không giải quyết được thì không tính) | 0,99 USD / outcome (khoảng 25.740đ), có cam kết tối thiểu hằng tháng, không tính ghế | https://www.intercom.com/pricing | 15/12/2026 |
| Zendesk AI agents | AI agent tự giải quyết ticket, chat của khách | Automated resolution (AR), kèm ghế agent | Ghế 19–115 USD/agent/tháng (trả năm) đã gồm 5–10 AR/agent; AR thêm 1,50 USD (cam kết) hoặc 2,00 USD (trả theo lượt) | https://www.zendesk.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage đếm theo kết quả hẹp: tính tiền mỗi hội thoại hoàn thành (trợ lý tự trả lời xong, không chuyển người), 5.800đ/hội thoại; ca chuyển người không tính tiền.
2. Attribution và autonomy, bằng chứng: autonomy trung bình (containment 70% theo eval, 30% vẫn cần người) và attribution trung bình (log đếm chắc chắn được hội thoại hoàn thành, nhưng chưa chứng minh được phụ huynh đăng ký nhờ trợ lý), nên ma trận gợi ý đếm theo lượng dùng chứ chưa phải outcome "đăng ký khóa".
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: không lệch hẳn mà chọn một đơn vị đứng giữa usage và outcome, vì thị trường (Intercom Fin 0,99 USD/outcome, Zendesk 1,50–2,00 USD/automated resolution) đã dạy người mua quen trả theo "cuộc được giải quyết"; bán theo lịch học thử hay theo đăng ký khóa thì sẽ bị cãi kiểu "phụ huynh đăng ký vì quảng cáo, không phải vì chatbot", nên để đó làm hướng sau 6 tháng, khi đã đo được attribution.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Rủi ro "một khách dùng gấp mười lần" do mình gánh ít, vì mỗi hội thoại hoàn thành đều có tiền đi kèm (giá 5.800đ so với chi phí AI 671đ). Phần chi phí cố định (hạ tầng 1,2 triệu/tháng) được phủ khi có ít nhất khoảng 300 hội thoại hoàn thành/tháng. Nếu pilot cho thấy có trung tâm nhỏ dưới mức đó, sẽ thêm phí nền tối thiểu.
