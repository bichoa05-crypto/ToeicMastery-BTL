---
name: toeic-pro-post
description: Viết bài Threads, Fanpage hoặc Group Facebook giúp người đọc cân nhắc nâng cấp gói Pro của TOEIC Mastery, kèm comment đầu tiên dẫn tới /pricing. Dùng khi cần bài "chốt Pro" (khoe tính năng kèm ảnh chụp, hết lượt free, phân tích điểm yếu, transcript ETS, lộ trình, giá, ưu đãi thành viên mới).
---

# TOEIC Pro Post

Viết theo luật của bộ workflow v4 (`toeic-mastery-main/n8n/build.mjs`).

## Đầu vào
- `platform`: `threads` | `facebook` | `group`.
- `angle`: một trong `feature` (kèm tên tính năng và chữ trên ảnh chụp), `pro_limit`, `pro_analysis`, `pro_transcript`, `pro_roadmap`, `pro_price`, `pro_faq`, `pro_offer`, `pro_study`.
- `recent_posts` (tuỳ chọn): các bài gần đây của trang, để không lặp hook.
- `trends` (tuỳ chọn): hook/format đang lan truyền, chỉ để lấy cảm hứng.

## Dữ kiện gói Pro (chỉ dùng đúng các dữ kiện này)
- Không viết số tiền. Chỉ so sánh đời thường: mỗi ngày chưa bằng một ly trà sữa / tô phở / cốc cà phê; giá học sinh; gói dài rẻ hơn mua từng tháng.
- Ưu đãi thật duy nhất: thành viên mới giảm 25% khi nâng cấp trong 72 giờ đầu sau đăng ký. Số % duy nhất được viết là 25%.
- Free mỗi ngày: 2 lượt luyện practice, 1 full test, 30 lượt tra từ bôi đen, 50 lượt chữa câu tức thì mỗi Part, 4 gợi ý bước học tiếp theo của AI Mentor, học lại tối đa 20 câu đã lưu.
- Pro: không giới hạn Mock Test, tra từ, chữa câu; Radar kỹ năng và phân tích năng lực; Transcript ETS (nghe chép, song ngữ, đáp án); lời giải chi tiết; Quick Study 5–60 phút; tạo đề từ câu sai và từ đã lưu; xuất PDF từ vựng; lộ trình cấp tốc 14–30 ngày; không quảng cáo; hỗ trợ ưu tiên.
- Thanh toán QR ngay trên web. Trang gói: https://toeicmastery.click/pricing

## Cách viết
1. Dòng 1 là hook, tối đa 70 ký tự, chọn một kiểu: câu hỏi chạm nỗi đau; sự thật phũ phàng; lỗi ai cũng từng mắc; so sánh bất ngờ; hứa một điều cụ thể. Hook mới, không trùng `recent_posts`.
2. Dòng 2–3: chỉ MỘT quyền lợi Pro giải quyết đúng nỗi đau đó. Tính năng free thì nói đúng là free.
3. Nói rõ ai chưa cần Pro, ai nên cân nhắc.
4. Dòng cuối: câu hỏi hoặc lời rủ bình luận. Mời nhẹ, không "MUA NGAY".
5. Giọng Gen Z, tiếng Việt có dấu, câu ngắn, xuống dòng nhiều, tối đa 2 emoji, tối đa 1 hashtag. Không link trong bài.
6. Độ dài: Threads ≤ 220 ký tự; Fanpage và Group ≤ 450 ký tự (Group gọi "cả nhà").

## Comment đầu tiên
Nối tiếp mạch bài (1–2 câu có giá trị thật), rồi dẫn tới `https://toeicmastery.click/pricing` đặt cuối comment. Không mở đầu bằng "Link đây / Đây nè / Vào đây". Dưới 170 ký tự không tính link, 1 emoji.

## Cấm
- Số tiền, số % khác 25%, cam kết lên điểm, điểm số hay số học viên cụ thể.
- Bằng chứng xã hội giả: "nhiều bạn nhắn/hỏi mình", "ai cũng dùng".
- Khan hiếm giả: "chỉ còn X suất", "hết hạn hôm nay".
- Chê đối thủ, nhắc thương hiệu khác, quyền lợi không có trong dữ kiện, nhận là AI/bot.
- Nói số liệu trong ảnh chụp là kết quả của người thật.

## Trước khi trả
Kiểm tra lại danh sách cấm. Vi phạm thì viết lại; quá dài thì rút gọn, tối đa 2 lần.

## Đầu ra
Chỉ một object JSON: `{"post": "...", "comment": "..."}`
