# 2. Bộ AI Skills dùng trong bài tập lớn

Skill là một file `SKILL.md` theo chuẩn Agent Skills: phần đầu có `name` và `description`, phần sau hướng dẫn AI agent làm một việc theo đúng quy trình và định dạng đầu ra. Claude Code tự nạp skill khi yêu cầu khớp `description`.

Bộ skill của nhóm gồm:

1. **7 skill nhóm tự viết** cho TOEIC Mastery, nằm ngay trong thư mục này (bản cài sẵn ở [.claude/skills/](../../.claude/skills/)).
2. **Skill tham khảo** có sẵn trong Claude Code của nhóm, dùng làm nền khi viết prompt và skill.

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

### Cài và thử

Mở Claude Code tại thư mục gốc repo này: 7 skill trong `.claude/skills/` được nạp tự động. Muốn dùng ở dự án khác thì chép thư mục skill vào `.claude/skills/` của dự án đó (hoặc `~/.claude/skills/` để dùng mọi nơi). Ví dụ:

- `Giải thích giúp mình: "The manager ___ the report before the meeting." (A) review (B) reviews (C) reviewed (D) reviewing` → `toeic-question-explainer`
- `Viết bài Threads chốt Pro góc "không biết mình yếu ở đâu"` → `toeic-pro-post`, rồi `toeic-brand-guard`
- `Đọc file SO_LIEU_CAC_KENH.md và viết báo cáo KPI tuần` → `toeic-kpi-report`

## 2.2. Skill tham khảo

Các skill dưới đây có sẵn trong Claude Code của nhóm (plugin), không lưu trong repo. Nhóm dùng chúng làm nền khi viết prompt và skill riêng.

| Skill / plugin | Dùng cho | Cách áp dụng trong dự án |
|---|---|---|
| `seo`, `seo-technical`, `seo-schema`, `seo-sitemap` | Website | Sitemap, robots, dữ liệu có cấu trúc cho trang công khai (/, /blog, /huong-dan, /tu-vung, /thi-thu-mien-phi) |
| `seo-content-brief`, `seo-cluster` | Blog | Chọn chủ đề và từ khoá cho Blog Autopilot (bảng `SeoTopic`) |
| `marketing:content-creation`, `marketing:draft-content` | Threads, Fanpage | Quy tắc hook, độ dài, giọng thương hiệu cho bài mạng xã hội |
| `marketing:performance-report`, `data:analyze`, `dataviz` | Báo cáo | Cấu trúc báo cáo KPI và cách chọn biểu đồ trên Data Studio |
| `claude-api` | AI Mentor, workflow | Cách gọi mô hình, cấu hình sinh, đầu ra JSON |

## 2.3. Tài liệu thầy gửi và cách nhóm áp dụng

| Tài liệu | Là gì | Nhóm áp dụng |
|---|---|---|
| n8n | Nền tảng tự động hoá, xây AI agent | Đã dùng: Tutor Agent, Threads v2/v3, Reply Bot, bộ workflow v4 (Threads, Fanpage, Group, Học mỗi ngày) |
| marketingskills | Bộ skill marketing cho AI agent | Tham khảo cấu trúc `SKILL.md` (đầu vào, quy trình, cấm, đầu ra) để viết 7 skill riêng |
| agency-agents | Thư viện "nhân sự AI" theo phòng ban | Tham khảo vai Social Media / Content Creator khi viết role prompt cho admin Threads và Fanpage |
| Bài HBS về Willingness to Pay | Mô hình "value stick" | Bài chốt Pro nói giá bằng so sánh đời thường (ly trà sữa / tô phở), nêu rõ ai chưa cần Pro, chỉ một quyền lợi cụ thể mỗi bài |
| Looker Studio (Data Studio) | Công cụ dashboard | Đã dùng: báo cáo 8 trang Website, Threads, Fanpage, Group FB, So sánh kênh ([4_Bao_cao_so_lieu](../4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md)) |
| claude-ads | Skill kiểm tra tài khoản quảng cáo trả phí | Chưa dùng: dự án gần như không chạy quảng cáo (Paid Search 4 phiên) |
| claude-team-dashboard | Bảng theo dõi nhóm agent của Claude Code | Không dùng: agent chạy trên n8n |
| Whiteboard, Canva Whiteboard, FigJam | Bảng trắng làm việc nhóm | Tuỳ chọn khi họp nhóm lên ý tưởng nội dung |
