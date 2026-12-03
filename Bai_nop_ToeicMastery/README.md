# Bài nộp – Website và AI Agent cho TOEIC Mastery

[TOEIC Mastery](https://toeicmastery.click) là website luyện thi TOEIC Listening & Reading cho người Việt: luyện đề, từ vựng 20 ngày, ngữ pháp Part 5–6, AI Mentor, gói Pro. Nhóm xây website bằng AI lập trình và xây các AI Agent trên n8n + Gemini để đăng bài, trả lời bình luận trên Threads, Fanpage và Group Facebook.

| Phần | Nội dung |
|---|---|
| [1. AI Prompt Engineering](1_AI_Prompt_Engineering/README.md) | 7 prompt xây website (P1–P7); prompt của 7 nhóm AI Agent (Tutor, AI Mentor, Blog SEO, Threads v2/v3, Reply Bot, bộ v4 Threads + Facebook + Group); các kỹ thuật prompt; kết quả đo được |
| [2. Bộ AI Skills](2_Bo_AI_Skills/README.md) | 35 skill: 7 skill nhóm tự viết, 28 skill tham khảo (giao diện, SEO, marketing, phân tích dữ liệu), tài liệu thầy gửi và cách áp dụng |
| [3. Workflow n8n](3_Workflow_n8n/README.md) | 8 workflow v4 đang chạy, 5 workflow bản trước, cách import và chạy |
| [4. Báo cáo số liệu](4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md) | **File báo cáo tổng hợp: [ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf](4_Bao_cao_so_lieu/ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf)** – gồm số liệu GA4, số liệu các kênh truyền thông, so sánh giữa các kênh và chỉ số KPI đã vượt; kèm bản chép số liệu và ảnh từng trang |

> **Ghi chú về file báo cáo:** [ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf](4_Bao_cao_so_lieu/ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf) là bản gộp toàn bộ báo cáo, gồm **số liệu GA4**, **số liệu các kênh truyền thông** (Threads, Fanpage, Group Facebook), **so sánh giữa các kênh** và **các chỉ số KPI đã vượt**.

## Số liệu chính (01/09 – 03/12/2026)

| Kênh | Chỉ số |
|---|---|
| Website | 5.551 người dùng, 12.450 phiên, 49.061 lượt xem, tỷ lệ tương tác 54,91%, thời lượng phiên 07:30, 967 người đăng ký, 62 lượt mua Pro, doanh thu 11,91 triệu đồng |
| Threads chính @toeicmasteryy | 23.854 lượt xem, 741 tương tác (3,11%), 88 người theo dõi |
| Threads hỗ trợ (6 tài khoản) | 496.464 lượt xem, 6.223 tương tác (1,25%) |
| Threads → website | 2.638 phiên, 2.077 người dùng mới, tỷ lệ tương tác 66,34% |
| Fanpage Facebook | 38.055 lượt xem, 54 bài, 1.833 tương tác (4,82%), 365 người theo dõi mới |
| Group Facebook | 109 thành viên, 39 bài, 265 tương tác |
| Google Search | 312 lượt nhấp, 415 lượt hiển thị, vị trí trung bình 4,7 |

## KPI đã vượt (7/8 chỉ tiêu)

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

Chi tiết và nhận xét: [mục 6 – Chỉ số KPI đã vượt](4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md#6-chỉ-số-kpi-đã-vượt).

## Cấu trúc thư mục

```
Bai_nop_ToeicMastery/
├── 1_AI_Prompt_Engineering/
│   ├── README.md                           Tổng quan, kỹ thuật, kết quả
│   ├── 1_Prompt_Xay_Website.md             7 prompt xây website
│   ├── 2_Prompt_AI_Agents.md               Prompt của các AI Agent
│   └── Bo_Prompt_AI_Agent_ToeicMastery.docx  Bản Word
├── 2_Bo_AI_Skills/
│   ├── README.md                           Danh sách skill và cách áp dụng
│   ├── toeic-tutor/SKILL.md
│   ├── toeic-question-explainer/SKILL.md
│   ├── toeic-threads-post/SKILL.md
│   ├── toeic-pro-post/SKILL.md
│   ├── toeic-seo-blog/SKILL.md
│   ├── toeic-brand-guard/SKILL.md
│   └── toeic-kpi-report/SKILL.md
├── 3_Workflow_n8n/
│   ├── README.md
│   └── workflows_v1/                       Tutor Agent + Threads v1–v3
└── 4_Bao_cao_so_lieu/
    ├── SO_LIEU_CAC_KENH.md
    ├── ToeicMastery_Bao_cao_so_lieu_va_KPI.pdf   Báo cáo gộp: GA4, các kênh, so sánh kênh, KPI
    └── anh/                                Ảnh 8 trang báo cáo
```

- Website: https://toeicmastery.click
- Kênh Threads: https://www.threads.com/@toeicmasteryy
- Báo cáo Data Studio: https://datastudio.google.com/reporting/10ad48ac-cd93-4ae9-86d9-ce6bf68c6c47
