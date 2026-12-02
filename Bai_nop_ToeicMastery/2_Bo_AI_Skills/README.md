# 2. Bộ AI Skills dùng trong bài tập lớn

Skill là một file `SKILL.md` theo chuẩn Agent Skills: phần đầu có `name` và `description`, phần sau hướng dẫn AI agent làm một việc theo đúng quy trình và định dạng đầu ra. Agent tự chọn skill khi yêu cầu khớp với `description`.

Bộ skill của nhóm gồm 2 phần, tổng cộng **35 skill**:

1. **7 skill nhóm tự viết** cho TOEIC Mastery, nằm ngay trong thư mục này.
2. **28 skill tham khảo** từ các bộ skill mã nguồn mở, dùng làm nền khi xây website, làm SEO, viết nội dung và làm báo cáo.

Toàn bộ 35 skill được lưu trong repo tại [.claude/skills/](../../.claude/skills/). Mọi skill marketing đọc hồ sơ thương hiệu [product-marketing.md](../../.claude/product-marketing.md) trước khi làm việc.

## 2.1. Skill nhóm tự viết

| Skill | Việc skill làm | Dùng ở | Dữ liệu dùng |
|---|---|---|---|
| [toeic-tutor](toeic-tutor/SKILL.md) | Dạy và giải đáp TOEIC L&R: ngữ pháp Part 5–6, từ vựng, chiến thuật Part 1–7, lộ trình | Tutor Agent (n8n), AI Mentor | Cấu trúc đề TOEIC chuẩn (200 câu, 7 Part, thang 10–990) |
| [toeic-question-explainer](toeic-question-explainer/SKILL.md) | Giải thích một câu hỏi: đáp án, vì sao đúng, vì sao từng đáp án khác sai, người học nhầm ở đâu | Màn xem lại bài, AI Mentor | Đề, đáp án, đáp án học viên chọn |
| [toeic-threads-post](toeic-threads-post/SKILL.md) | Viết bài Threads (khoe tính năng, mẹo/kiến thức) và trả lời bình luận | Threads v2, v3, Reply Bot | Nội dung trang web, danh sách tính năng có thật |
| [toeic-pro-post](toeic-pro-post/SKILL.md) | Viết bài chốt Pro cho Threads / Fanpage / Group kèm comment dẫn tới /pricing | Bộ workflow v4 (Threads 1–2, Facebook 1–2, Group hub) | Dữ kiện gói Pro thật, ảnh chụp tính năng, bài cũ, xu hướng |
| [toeic-seo-blog](toeic-seo-blog/SKILL.md) | Viết bài blog SEO 1200–1800 từ, trả về JSON (sections, FAQ, CTA, Google Ads) | Blog Autopilot trong website | Từ khoá, danh sách link nội bộ, dữ kiện TOEIC |
| [toeic-brand-guard](toeic-brand-guard/SKILL.md) | Kiểm duyệt nội dung trước khi đăng: đối thủ, "free", cam kết điểm, số bịa, link lạ, Pro không ghi Pro, lệch phạm vi | Sau mọi skill viết nội dung | Bài vừa viết + dữ kiện nguồn |
| [toeic-kpi-report](toeic-kpi-report/SKILL.md) | Đọc số liệu GA4, Search Console, Threads, Fanpage, Group và viết báo cáo KPI, nhận xét, đề xuất | Báo cáo Data Studio ([4_Bao_cao_so_lieu](../4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md)) | GA4, Search Console, Threads Insights, Meta Business Suite |

Prompt tương ứng với từng skill xem ở [1_AI_Prompt_Engineering](../1_AI_Prompt_Engineering/README.md).

**Cách các skill nối với nhau:**

```
toeic-threads-post / toeic-pro-post / toeic-seo-blog  →  toeic-brand-guard  →  đăng (hoặc viết lại)
toeic-tutor  →  toeic-question-explainer (khi học viên dán một câu hỏi)
số liệu các kênh  →  toeic-kpi-report  →  đề xuất sửa prompt
```

## 2.2. Skill tham khảo (28 skill)

### Giao diện và thiết kế website (4 skill)

Nguồn: bộ skill UI/UX mã nguồn mở (giấy phép MIT). Website dùng Next.js, Tailwind CSS, Radix UI, framer-motion, recharts.

| # | Skill | Việc làm | Áp dụng trong dự án |
|---|---|---|---|
| 1 | [ui-ux-pro-max](../../.claude/skills/ui-ux-pro-max/SKILL.md) | Thư viện phong cách, bảng màu, cặp font, quy tắc UX theo loại sản phẩm | Chọn phong cách cho web giáo dục, bố cục mobile-first, trạng thái rỗng / lỗi / đang tải |
| 2 | [design-system](../../.claude/skills/design-system/SKILL.md) | Hệ thống token (màu, chữ, khoảng cách) 3 lớp | Biến màu và theme sáng/tối (`next-themes`), theme động của gói Pro |
| 3 | [ui-styling](../../.claude/skills/ui-styling/SKILL.md) | Tailwind CSS + shadcn/ui + Radix, giao diện truy cập được | Thành phần giao diện trong `src/components/ui` (dialog, tabs, select, tooltip…) |
| 4 | [banner-design](../../.claude/skills/banner-design/SKILL.md) | Thiết kế banner cho mạng xã hội, quảng cáo, web | Banner trang chủ, ảnh bìa Fanpage và Group |

### SEO website (13 skill)

Nguồn: [claude-seo](https://github.com/AgriciDaniel/claude-seo) (giấy phép MIT).

| # | Skill | Việc làm | Áp dụng trong dự án |
|---|---|---|---|
| 5 | [seo](../../.claude/skills/seo/SKILL.md) | Skill điều phối, chọn skill SEO con theo yêu cầu | Điểm vào cho mọi việc SEO |
| 6 | [seo-audit](../../.claude/skills/seo-audit/SKILL.md) | Kiểm tra SEO toàn site, chấm điểm sức khoẻ | Rà các trang công khai trước khi nộp sitemap |
| 7 | [seo-technical](../../.claude/skills/seo-technical/SKILL.md) | Crawl, index, robots.txt, Core Web Vitals, bảo mật | `robots.ts`, trang cần đăng nhập không cho index, sự kiện `web_vitals` trong GA4 |
| 8 | [seo-sitemap](../../.claude/skills/seo-sitemap/SKILL.md) | Kiểm tra và tạo sitemap XML | `sitemap.xml` chỉ gồm trang công khai (/, /blog, /huong-dan, /tu-vung, /thi-thu-mien-phi) |
| 9 | [seo-schema](../../.claude/skills/seo-schema/SKILL.md) | Dữ liệu có cấu trúc JSON-LD | Schema Article, FAQPage cho bài blog |
| 10 | [seo-page](../../.claude/skills/seo-page/SKILL.md) | Phân tích SEO một trang | Title, meta description, H1 của từng trang |
| 11 | [seo-content](../../.claude/skills/seo-content/SKILL.md) | Chất lượng nội dung, E-E-A-T, nội dung mỏng | Điều kiện tự đăng của Blog Autopilot (≥ 900 từ, ≥ 4 mục, ≥ 2 FAQ) |
| 12 | [seo-content-brief](../../.claude/skills/seo-content-brief/SKILL.md) | Dàn ý bài viết theo từ khoá | Trường `title`, `angle`, `intent` của bảng `SeoTopic` |
| 13 | [seo-cluster](../../.claude/skills/seo-cluster/SKILL.md) | Gom cụm chủ đề, mô hình hub-and-spoke | Cụm từ vựng / ngữ pháp / từng Part, liên kết nội bộ |
| 14 | [seo-programmatic](../../.claude/skills/seo-programmatic/SKILL.md) | Trang sinh hàng loạt từ dữ liệu | Trang /tu-vung/[chủ đề] và /huong-dan/[slug] |
| 15 | [seo-images](../../.claude/skills/seo-images/SKILL.md) | Alt text, định dạng, kích thước ảnh | Ảnh trong bài blog và trang hướng dẫn |
| 16 | [seo-geo](../../.claude/skills/seo-geo/SKILL.md) | Tối ưu để được ChatGPT, Gemini, Perplexity trích dẫn | Đoạn trả lời ngắn và FAQ ở đầu bài blog |
| 17 | [seo-plan](../../.claude/skills/seo-plan/SKILL.md) | Kế hoạch SEO, lịch nội dung | Lộ trình đẩy từ khoá chung sau khi báo cáo cho thấy chỉ có truy vấn thương hiệu |

### Marketing và nội dung (7 skill)

Nguồn: plugin `marketing` của Anthropic (giấy phép Apache 2.0).

| # | Skill | Việc làm | Áp dụng trong dự án |
|---|---|---|---|
| 18 | [content-creation](../../.claude/skills/content-creation/SKILL.md) | Viết nội dung theo kênh: bài mạng xã hội, blog, email | Khung bài Threads, Fanpage, Group |
| 19 | [draft-content](../../.claude/skills/draft-content/SKILL.md) | Soạn nháp nội dung theo giọng thương hiệu | Bản nháp trước khi đưa vào prompt của workflow |
| 20 | [campaign-plan](../../.claude/skills/campaign-plan/SKILL.md) | Lập kế hoạch chiến dịch: mục tiêu, kênh, lịch, KPI | Kế hoạch seeding Threads chính + 6 tài khoản hỗ trợ, Fanpage, Group |
| 21 | [brand-review](../../.claude/skills/brand-review/SKILL.md) | Rà nội dung theo giọng và quy định thương hiệu | Nền cho skill `toeic-brand-guard` |
| 22 | [competitive-brief](../../.claude/skills/competitive-brief/SKILL.md) | Phân tích đối thủ, định vị | Tìm hook đang lan truyền (prompt tìm xu hướng), không nhắc tên đối thủ trong bài |
| 23 | [email-sequence](../../.claude/skills/email-sequence/SKILL.md) | Chuỗi email chăm sóc | Email chào mừng, nhắc ưu đãi 72 giờ (mẫu EmailJS trong `luu_tru/`) |
| 24 | [performance-report](../../.claude/skills/performance-report/SKILL.md) | Báo cáo hiệu quả marketing theo kênh | Nền cho skill `toeic-kpi-report` |

### Phân tích dữ liệu và báo cáo (4 skill)

Nguồn: plugin `data` của Anthropic (giấy phép Apache 2.0).

| # | Skill | Việc làm | Áp dụng trong dự án |
|---|---|---|---|
| 25 | [analyze](../../.claude/skills/analyze/SKILL.md) | Trả lời câu hỏi từ dữ liệu, tìm insight | Nhận xét ở từng trang báo cáo (phễu, nguồn, giữ chân) |
| 26 | [build-dashboard](../../.claude/skills/build-dashboard/SKILL.md) | Thiết kế dashboard nhiều trang | Bố cục 8 trang báo cáo Data Studio |
| 27 | [create-viz](../../.claude/skills/create-viz/SKILL.md) | Chọn và dựng biểu đồ | Biểu đồ đường, tròn, cột chồng, phễu trong báo cáo |
| 28 | [data-visualization](../../.claude/skills/data-visualization/SKILL.md) | Nguyên tắc trực quan hoá dữ liệu | Màu, nhãn, thứ tự các biểu đồ |

### Skill viết content tiếng Việt (tham khảo, không lưu trong repo)

| Skill | Dùng cho |
|---|---|
| 6-cong-thuc-viet-content-co-ban | 6 công thức viết content (AIDA, PAS…) cho bài Fanpage và Group |
| bat-trend-xuong-in | Bắt trend mạng xã hội để lên ý tưởng bài |

Hai skill này không có giấy phép phát hành lại nên chỉ ghi tên.

Giấy phép của các skill tham khảo: [LICENSE-claude-seo](../../.claude/skills/LICENSE-claude-seo) (MIT), [LICENSE-anthropic-plugins](../../.claude/skills/LICENSE-anthropic-plugins) (Apache 2.0); các skill giao diện ghi giấy phép MIT trong `SKILL.md` hoặc `LICENSE.txt` của từng thư mục.

## 2.3. Tài liệu thầy gửi và cách nhóm áp dụng

| Tài liệu | Là gì | Nhóm áp dụng |
|---|---|---|
| n8n | Nền tảng tự động hoá, xây AI agent | Đã dùng: Tutor Agent, Threads v2/v3, Reply Bot, bộ workflow v4 (Threads, Fanpage, Group, Học mỗi ngày) |
| marketingskills | Bộ skill marketing cho AI agent | Tham khảo cấu trúc `SKILL.md` (đầu vào, quy trình, cấm, đầu ra) để viết 7 skill riêng |
| agency-agents | Thư viện "nhân sự AI" theo phòng ban | Tham khảo vai Social Media / Content Creator khi viết role prompt cho admin Threads và Fanpage |
| Bài HBS về Willingness to Pay | Mô hình "value stick" | Bài chốt Pro nói giá bằng so sánh đời thường (ly trà sữa / tô phở), nêu rõ ai chưa cần Pro, chỉ một quyền lợi cụ thể mỗi bài |
| Looker Studio (Data Studio) | Công cụ dashboard | Đã dùng: báo cáo 8 trang Website, Threads, Fanpage, Group FB, So sánh kênh ([4_Bao_cao_so_lieu](../4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md)) |
| claude-ads | Skill kiểm tra tài khoản quảng cáo trả phí | Chưa dùng: dự án gần như không chạy quảng cáo (Paid Search 4 phiên) |
| claude-team-dashboard | Bảng theo dõi nhóm agent | Không dùng: agent chạy trên n8n |
| Whiteboard, Canva Whiteboard, FigJam | Bảng trắng làm việc nhóm | Tuỳ chọn khi họp nhóm lên ý tưởng nội dung |
