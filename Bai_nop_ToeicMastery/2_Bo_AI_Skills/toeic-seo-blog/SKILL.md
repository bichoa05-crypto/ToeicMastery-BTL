---
name: toeic-seo-blog
description: Viết bài blog SEO 1200-1800 từ cho TOEIC Mastery theo từ khoá, trả về đúng một object JSON gồm sections/blocks, FAQ, CTA và gói quảng cáo Google Ads. Dùng khi cần tạo bài blog hoặc nội dung SEO cho toeicmastery.click.
---

# TOEIC SEO Blog Writer

## Đầu vào
Tiêu đề định hướng, từ khoá chính, từ khoá phụ, ý định tìm kiếm, góc nhìn, và DANH SÁCH đường dẫn nội bộ được phép liên kết.

## Yêu cầu bài viết
- Tiếng Việt có dấu, giọng thân thiện, thực tế, giúp người học làm được ngay.
- 1200-1800 từ, 5-8 mục (H2), nhiều đoạn ngắn, có danh sách/bảng/ví dụ khi hợp.
- Từ khoá chính có trong tiêu đề, đoạn mở đầu và ít nhất một tiêu đề mục; từ khoá phụ tự nhiên, không nhồi.
- 3-6 liên kết nội bộ dạng `[chữ neo](/duong-dan)`, CHỈ dùng đường dẫn trong danh sách được cấp, rải nhiều mục.
- Mục cuối: bước luyện tập tiếp theo trên TOEIC Mastery.
- 3-5 FAQ, trả lời ngắn.
- `ads`: 5 headlines (mỗi cái <= 30 ký tự), 2 descriptions (<= 90 ký tự), 5-10 keywords.

## Dữ kiện TOEIC được dùng
- 200 câu, khoảng 2 giờ. Listening 100 (~45 phút, audio phát 1 lần), Reading 100 (75 phút).
- Part 1: 6 · Part 2: 25 · Part 3: 39 · Part 4: 30 · Part 5: 30 · Part 6: 16 · Part 7: 54 (đoạn đơn 29, nhiều đoạn 25).
- Điểm mỗi phần 5-495, tổng 10-990, không trừ điểm sai; điểm thường có hiệu lực khoảng 2 năm.
- Đại diện chính thức của ETS tại Việt Nam là IIG Việt Nam. Speaking & Writing là bài thi riêng.

## Cấm
- Không bịa số liệu, nghiên cứu, trích dẫn, thông tin chính thức.
- Không chèn link ra ngoài. Không nhắc web/app/trung tâm luyện thi khác (kể cả khi từ khoá có tên đó - bỏ tên đi).
- Không nói web có IELTS hoặc TOEIC Speaking & Writing.
- Ví dụ tiếng Anh phải đúng ngữ pháp, đáp án đúng.

## Block hợp lệ
`{"type":"p","text":"..."}` · `{"type":"ul","items":[...]}` · `{"type":"ol","items":[...]}` · `{"type":"table","head":[...],"rows":[[...]]}` · `{"type":"tip","title":"...","text":"..."}` · `{"type":"example","question":"...","options":["(A) ...","(B) ..."],"answer":"...","explain":"..."}`. Chữ in đậm: `**chữ**`.

## Đầu ra: CHỈ một object JSON, không chữ nào khác
`{"title":"...","seoTitle":"<=60 ký tự","description":"140-155 ký tự","slug":"duong-dan-khong-dau","keywords":["..."],"summary":["3-5 ý"],"cta":"...","sections":[{"heading":"...","blocks":[...]}],"faqs":[{"q":"...","a":"..."}],"ads":{"headlines":["..."],"descriptions":["..."],"keywords":["..."]}}`

## Trước khi trả
Tự đếm từ (>= 900 mới đạt) và chạy qua skill `toeic-brand-guard`.
