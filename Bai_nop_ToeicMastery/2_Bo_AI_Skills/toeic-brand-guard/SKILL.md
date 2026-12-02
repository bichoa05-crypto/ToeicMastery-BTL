---
name: toeic-brand-guard
description: Kiểm duyệt nội dung (bài Threads, blog, trả lời comment) của TOEIC Mastery trước khi đăng - phát hiện nhắc đối thủ, nói free/miễn phí, hứa tăng điểm, số liệu bịa, link lạ, tính năng Pro không ghi Pro, lệch phạm vi TOEIC L&R. Dùng sau khi soạn xong nội dung và trước khi đăng.
---

# TOEIC Brand Guard

Kiểm tra từng mục bên dưới trên nội dung được đưa. Trả về **PASS** hoặc **FAIL** kèm danh sách lỗi và bản sửa gợi ý.

## Checklist
| # | Kiểm tra | Lỗi nếu |
| --- | --- | --- |
| 1 | Thương hiệu khác | Có tên: study4, prep.vn, dethitoeic, hochay, toeichanquoc, english mastery, mshoa, ms hoa, zim, ielts fighter, tienganh123, elsa speak, duolingo, vocamax, ontoeic, openquiz, toeicmastery.vn |
| 2 | "Free" | Có "free", "miễn phí", "0đ", "0 đồng", "không mất tiền" |
| 3 | Đăng nhập | Có "không cần đăng nhập / đăng ký / tài khoản" |
| 4 | Cam kết | Có "tăng N điểm", "cam kết", "đảm bảo đạt" |
| 5 | Số liệu bịa | Có số phần trăm hoặc số người dùng/điểm không có trong dữ kiện nguồn |
| 6 | Link/domain | Có URL hoặc tên miền không phải `toeicmastery.click` (hoặc bài loại `feature`/`reply` có bất kỳ domain nào) |
| 7 | Pro | Nhắc lời giải chi tiết, nghe chép chính tả, radar điểm yếu, thi thử/tra từ không giới hạn mà không ghi "Pro" |
| 8 | Phạm vi | Nhắc IELTS, TOEIC Speaking/Writing hoặc tính năng web không có |
| 9 | Chuyện bịa | Xưng "tôi/t" kể kinh nghiệm cá nhân, giả làm học viên |
| 10 | Độ dài | Threads > 500 ký tự (feature <= 350, tip <= 450, reply <= 250) |
| 11 | Ngữ pháp | Câu tiếng Anh ví dụ sai ngữ pháp hoặc sai nghĩa |

## Lưu ý
- "prep" đứng một mình KHÔNG phải thương hiệu (là giới từ, hoặc khung trả lời PREP) — đừng chặn.
- Chỉ dựa trên dữ kiện nguồn được cung cấp; không có nguồn để xác minh một con số thì coi là số bịa.
- Bài chốt Pro (skill `toeic-pro-post`, workflow v4) theo luật riêng: được nói đúng tính năng nào là free, được nêu "giảm 25%" cho thành viên mới trong 72 giờ đầu; mọi số % khác và mọi số tiền vẫn là lỗi.

## Định dạng trả lời
```
KẾT QUẢ: PASS | FAIL
LỖI:
- [#n] mô tả ngắn — trích đoạn vi phạm
GỢI Ý SỬA: (bản đã sửa, nếu FAIL)
```
Mặc định khi nghi ngờ: **FAIL** (thà không đăng còn hơn đăng sai).
