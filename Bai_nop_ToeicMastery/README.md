# Bài nộp – Website và AI Agent cho TOEIC Mastery

[TOEIC Mastery](https://toeicmastery.click) là website luyện thi TOEIC Listening & Reading cho người Việt: luyện đề, từ vựng 20 ngày, ngữ pháp Part 5–6, AI Mentor, gói Pro. Nhóm xây website bằng AI lập trình và xây các AI Agent trên n8n + Gemini để đăng bài, trả lời bình luận trên Threads, Fanpage và Group Facebook.

| Phần | Nội dung |
|---|---|
| [1. AI Prompt Engineering](1_AI_Prompt_Engineering/README.md) | 7 prompt xây website (P1–P7); prompt của 7 nhóm AI Agent (Tutor, AI Mentor, Blog SEO, Threads v2/v3, Reply Bot, bộ v4 Threads + Facebook + Group); các kỹ thuật prompt; kết quả đo được |
| [2. Bộ AI Skills](2_Bo_AI_Skills/README.md) | 35 skill: 7 skill nhóm tự viết, 28 skill tham khảo (giao diện, SEO, marketing, phân tích dữ liệu), tài liệu thầy gửi và cách áp dụng |
| [3. Workflow n8n](3_Workflow_n8n/README.md) | 8 workflow v4 đang chạy, 5 workflow bản trước, cách import và chạy |
| [4. Báo cáo số liệu](4_Bao_cao_so_lieu/SO_LIEU_CAC_KENH.md) | Website (GA4, Search Console), Threads, Fanpage, Group Facebook, so sánh kênh; kèm PDF và ảnh 8 trang báo cáo Data Studio |

## Số liệu chính (01/09 – 02/12/2026)

| Kênh | Chỉ số |
|---|---|
| Website | 5.516 người dùng, 12.322 phiên, tỷ lệ tương tác 54,93%, thời lượng phiên 07:30, 967 người đăng ký, 62 lượt mua Pro |
| Threads chính @toeicmasteryy | 23.854 lượt xem, 741 tương tác (3,11%), 85 người theo dõi |
| Threads hỗ trợ (6 tài khoản) | 496.464 lượt xem, 6.223 tương tác (1,25%) |
| Threads → website | 2.627 phiên, 2.067 người dùng mới, tỷ lệ tương tác 66,31% |
| Fanpage Facebook | 38.055 lượt xem, 54 bài, 1.833 tương tác (4,82%), 365 người theo dõi mới |
| Group Facebook | 109 thành viên, 39 bài, 265 tương tác |
| Google Search | 312 lượt nhấp, 415 lượt hiển thị, vị trí trung bình 4,7 |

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
    ├── Toeic_Mastery_Google_Analytics_Marketing_Website.pdf
    └── anh/                                Ảnh 8 trang báo cáo
```

- Website: https://toeicmastery.click
- Kênh Threads: https://www.threads.com/@toeicmasteryy
- Báo cáo Data Studio: https://datastudio.google.com/reporting/10ad48ac-cd93-4ae9-86d9-ce6bf68c6c47
