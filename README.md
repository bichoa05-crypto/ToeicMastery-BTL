# TOEIC Mastery – Website và AI Agent

Repo bài tập lớn: website luyện thi TOEIC, AI Agent marketing và báo cáo số liệu của [TOEIC Mastery](https://toeicmastery.click).

Website: [https://toeicmastery.click](https://toeicmastery.click)

| Thư mục | Nội dung |
|---|---|
| [Bai_nop_ToeicMastery/](Bai_nop_ToeicMastery/README.md) | **Bài nộp**: AI Prompt Engineering, Bộ AI Skills, workflow n8n, báo cáo số liệu các kênh |
| [toeic-mastery-main/](toeic-mastery-main/) | Mã nguồn website (Next.js + TypeScript + Prisma + PostgreSQL), kèm AI Mentor, Blog SEO Autopilot, trang quản trị và bộ workflow n8n v4 (`n8n/`) |
| [.claude/skills/](.claude/skills/) | 35 skill: 7 skill nhóm tự viết và 28 skill tham khảo (giao diện, SEO, marketing, phân tích dữ liệu); hồ sơ thương hiệu [product-marketing.md](.claude/product-marketing.md) |
| [luu_tru/](luu_tru/) | Mẫu email (EmailJS) dùng cho website, giữ lại để tham khảo |

Repo website đầy đủ (mã nguồn, workflow n8n, lịch sử commit): [toeic-mastery-main](https://github.com/duattn2005-arch/toeic-mastery-main).

## 📄 Báo cáo số liệu và KPI

**File báo cáo:** [ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf](Bai_nop_ToeicMastery/4_Bao_cao_so_lieu/ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf)

> **Ghi chú:** Báo cáo gồm **số liệu GA4**, **số liệu các kênh truyền thông** (Threads, Fanpage, Group Facebook), **so sánh giữa các kênh** và **các chỉ số KPI đã vượt**. Toàn bộ báo cáo đã được gộp vào một file PDF ở trên (kỳ báo cáo 01/09 – 03/12/2026). Bản chép số liệu dạng văn bản: [SO_LIEU_CAC_KENH.md](Bai_nop_ToeicMastery/4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md).

---

## 1. Tổng quan website

**TOEIC Mastery** là nền tảng luyện thi **TOEIC Listening & Reading** cho người Việt, tập trung vào sinh viên năm cuối và người mới đi làm cần chứng chỉ TOEIC. Website học được trên cả máy tính và điện thoại, đăng nhập bằng Google.

| Nhóm tính năng | Website có gì |
|---|---|
| **Luyện đề** | Đề thi thử đủ 200 câu / 7 Part, làm theo Part hoặc cả đề, có đồng hồ, chấm điểm theo thang 10–990, xem lại đáp án và giải thích; trang **Thi thử miễn phí** cho khách chưa đăng ký |
| **Listening & Reading** | Luyện riêng từng Part 1–7, transcript chia đoạn theo audio, luyện nghe chép chính tả |
| **Từ vựng** | Lộ trình **Từ vựng 20 ngày**, flashcard ôn tập ngắt quãng (SRS), lưu từ, từ vựng theo Part và theo band điểm |
| **Ngữ pháp** | Chủ điểm ngữ pháp Part 5–6 kèm bài tập |
| **Từ điển thông minh** | Bôi đen để tra từ ở bất kỳ trang nào, lưu thẳng vào sổ từ |
| **AI Mentor** | Trợ lý AI giải thích câu sai, chẩn đoán điểm yếu, gợi ý lộ trình học |
| **Thống kê & tiến độ** | Dashboard, phân tích điểm yếu theo Part, lịch sử bài làm, streak, XP và cửa hàng đổi XP |
| **Gói Pro** | Mở khoá đề và tính năng nâng cao; thanh toán tự động qua chuyển khoản/VNPay, mã kích hoạt, chương trình giới thiệu (affiliate) |
| **Blog SEO Autopilot** | Tự sinh bài blog SEO theo từ khoá (trang `/blog`, `/huong-dan`, `/tu-vung`) |
| **Trang quản trị** | Quản lý câu hỏi, đề, từ vựng, transcript, người dùng, thanh toán, SEO và xem số liệu GA4 |

Công nghệ: Next.js (App Router) · TypeScript · Tailwind CSS + shadcn/ui · Prisma + PostgreSQL · Google Analytics 4 (đo sự kiện học tập, đăng ký, mua hàng).

## 2. Workflow kết hợp các Skills

Nhóm dùng **AI Skills** (bộ quy tắc viết nội dung, kiểm duyệt, báo cáo) và **workflow n8n + Gemini** để vận hành toàn bộ vòng: tạo nội dung → kiểm duyệt → đăng → trả lời bình luận → đo số liệu → cải tiến prompt.

```
                 ┌─────────────────────── Website toeicmastery.click ───────────────────────┐
                 │  toeic-tutor · toeic-question-explainer (AI Mentor)                        │
                 │  toeic-seo-blog + bộ skill SEO (Blog SEO Autopilot)                        │
                 └──────────────────────────────────────────────────────────────────────────┘
                                                  ▲ link về web (UTM)
 Ảnh chụp tính năng ─┐                           │
 Xu hướng / bài cũ ──┼─► toeic-threads-post ──┐  │
 Dữ kiện gói Pro ────┘   toeic-pro-post ──────┼─► toeic-brand-guard ─► Đăng Threads / Fanpage / Group
                                              │     (vi phạm → tự viết lại)        │
                                              │                                    ▼
                                              │                     Tự trả lời bình luận (n8n)
                                              │                                    │
 GA4 · Search Console · Threads Insights · Meta ─► toeic-kpi-report ─► Báo cáo KPI ─► sửa prompt / kế hoạch
```

| Bước | Skill | Workflow n8n |
|---|---|---|
| Viết bài khoe tính năng, mẹo TOEIC | `toeic-threads-post` | Threads 1 – Bài ảnh tính năng (8:30, 19:30); Facebook 1 |
| Viết bài chốt Pro | `toeic-pro-post` | Threads 2 – Bài chốt PRO (10:30, 21:30); Facebook 2; Group hub (9:00) |
| Kiểm duyệt trước khi đăng | `toeic-brand-guard` | Node kiểm duyệt trong mọi workflow đăng bài |
| Trả lời bình luận | `toeic-threads-post` | Threads 3 (mỗi 20 phút), Facebook 3 (mỗi 15 phút) |
| Viết blog SEO | `toeic-seo-blog`, `seo-*` | Blog Autopilot trong website |
| Dạy và giải thích câu hỏi | `toeic-tutor`, `toeic-question-explainer` | Tutor Agent, AI Mentor |
| Báo cáo số liệu | `toeic-kpi-report`, `analyze`, `performance-report` | Báo cáo Data Studio → file PDF báo cáo |

Chi tiết: [Bộ AI Skills](Bai_nop_ToeicMastery/2_Bo_AI_Skills/README.md) · [Workflow n8n](Bai_nop_ToeicMastery/3_Workflow_n8n/README.md) · [Prompt](Bai_nop_ToeicMastery/1_AI_Prompt_Engineering/README.md).

## 3. Kết quả nổi bật (01/09 – 03/12/2026)

| Kênh | Kết quả |
|---|---|
| Website (GA4) | 5.551 người dùng, 12.450 phiên, 49.061 lượt xem, tỷ lệ tương tác 54,91%, thời lượng phiên 07:30, **967 người đăng ký**, **62 lượt mua Pro**, doanh thu **11,91 triệu đồng** |
| Threads (kênh chính + 6 kênh hỗ trợ) | **520.318 lượt xem**, 6.964 tương tác; kênh chính 88 người theo dõi |
| Fanpage Facebook | 38.055 lượt xem, 1.833 tương tác (4,82%), +365 người theo dõi |
| Group Facebook | 109 thành viên, 39 bài, 265 tương tác |
| Google Search | 312 lượt nhấp, CTR 75,18%, vị trí trung bình 4,7 |

### Chỉ số đã vượt KPI – 7/8 chỉ tiêu

| Kênh | Chỉ số | KPI đề ra | Thực nhận | Kết quả |
|---|---|---:|---:|---|
| Fanpage | Người dùng vào website | 2.000 | 4.154 | ✅ 208% |
| Fanpage | Người xem (Viewers) | 5.000 | 38.055 | ✅ 761% |
| Fanpage | Lượt xem (Views) | 1.000 | 6.381 | ✅ 638% |
| Threads | Người dùng vào website | 2.633 | 13.000 | ✅ 494% |
| Threads | Lượt xem | 20.000 | 496.464 | ✅ ~25 lần |
| Threads | Lượt đăng ký (theo dõi kênh chính) | 100 | 88 | 88% – chưa đạt |
| Group cộng đồng | Người dùng vào website | 300 | 512 | ✅ 171% |
| Group cộng đồng | Tổng thành viên | 100 | 109 | ✅ 109% |

Nguồn: [ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf](Bai_nop_ToeicMastery/4_Bao_cao_so_lieu/ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf) – mục *So sánh hiệu quả các kênh truyền thông → Kết quả đạt được*.
