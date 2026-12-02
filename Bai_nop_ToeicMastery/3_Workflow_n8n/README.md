# 3. Workflow n8n

Các AI Agent của TOEIC Mastery chạy trên [n8n](https://n8n.io), mô hình Google Gemini. Không có token hay API key nào trong các file: key nằm trong Credentials của n8n hoặc file `.env` (không đưa lên git).

## 3.1. Bộ workflow v4 (đang chạy)

File nằm ở [toeic-mastery-main/n8n/workflows/](../../toeic-mastery-main/n8n/workflows/), sinh ra từ [build.mjs](../../toeic-mastery-main/n8n/build.mjs). Hướng dẫn chạy chi tiết: [toeic-mastery-main/n8n/README.md](../../toeic-mastery-main/n8n/README.md).

| File | Workflow | Số node | Lịch | Việc làm |
|---|---|---|---|---|
| `threads-1-image-post.json` | Threads 1 – Bài ảnh tính năng → chốt PRO | 25 | 8:30 và 19:30 | Chọn tính năng, chụp màn hình ‖ tìm xu hướng ‖ đọc bài cũ, Gemini viết bài + comment, kiểm duyệt, đăng 3 bước (container → chờ Meta → publish), comment link |
| `threads-2-engagement-post.json` | Threads 2 – Bài chốt PRO | 27 | 10:30 và 21:30 | Xoay vòng 8 góc chốt Pro, ảnh tính năng Pro đính kèm comment, Gemini chọn link trong 17 trang sản phẩm |
| `threads-3-auto-reply.json` | Threads 3 – Tự trả lời comment | 17 | Mỗi 20 phút, 7h–24h | Tối đa 3 comment mỗi lượt, 60/ngày, đăng cách nhau 15–45 giây |
| `facebook-1-image-post.json` | Facebook 1 – Bài ảnh tính năng (Page) | 5 | Tắt (Fanpage do người đăng) | Như Threads 1 cho Fanpage |
| `facebook-2-engagement-post.json` | Facebook 2 – Bài tương tác (Page) | 4 | Tắt | Như Threads 2 cho Fanpage |
| `facebook-3-auto-reply.json` | Facebook 3 – Tự trả lời comment (Page) | 17 | Mỗi 15 phút, 7h–24h | Like rồi trả lời, tối đa 4/lượt, 80/ngày, mỗi bài gửi link 1 lần |
| `facebook-4-group-hub.json` | Facebook Group – Trung tâm nội dung | 21 | 9:00 mỗi ngày | Soạn 2 bài (ảnh tính năng + tương tác), kiểm duyệt, ghi vào Google Doc để admin đăng tay (Meta đã gỡ Groups API từ 4/2024) |
| `study-daily.json` | Học mỗi ngày – tài khoản showcase | 13 | 19:05 | Tài khoản showcase làm bài thật để streak và Thống kê có dữ liệu cho ảnh chụp |

Dịch vụ phụ trợ [n8n/helper/](../../toeic-mastery-main/n8n/helper/): `server.js` (chụp màn hình bằng Playwright, upload ảnh để Threads/Facebook tải được), `study.js` (buổi học của tài khoản showcase).

## 3.2. Bản trước (v1–v3) và Tutor Agent

Thư mục [workflows_v1/](workflows_v1/):

| File | Workflow | Ghi chú |
|---|---|---|
| `toeic-tutor-agent.json` | TOEIC Tutor AI Agent (Gemini) | Chat Trigger → AI Agent + Simple Memory (10 lượt). Import được ngay |
| `toeic-threads-hype-v3.json` | Threads v3 – khoe tính năng (ảnh + link ở comment) | 4 bài/ngày, dùng `screenshot-service.js` |
| `toeic-threads-auto-v2.json` | Threads v2 – nội dung từ website | 2 bài/ngày, chỉ viết từ trang công khai trong sitemap |
| `toeic-threads-replies.json` | Threads trả lời comment trên trang | Mỗi 20 phút, 7h–23h, không chèn link |
| `toeic-threads-auto.json` | Threads v1 – 10 bài/ngày | Đã bỏ: lấy nội dung từ web khác và dẫn sai tên miền. Giữ lại để so sánh |
| `image-upload-helper.json` | Workflow phụ upload ảnh cho v1 | Đã bỏ |
| `screenshot-service.js`, `login-helper.js`, `browser-config.js`, `start-all.js` | Dịch vụ chụp ảnh (Puppeteer, cổng 3001) cho v3 | `npm start` chạy cả dịch vụ và n8n |

**Quá trình cải tiến:** v1 lấy bài từ web khác nên nhắc tên đối thủ và dẫn link sai → v2 chỉ viết từ trang của chính website, thêm bộ kiểm tra chặn thương hiệu và link lạ → v3 thêm ảnh chụp tính năng thật, link chuyển xuống comment → v4 gộp Threads + Fanpage + Group, thêm tìm xu hướng, đọc bài cũ để không lặp hook, tự viết lại khi vi phạm và chốt Pro bằng dữ kiện thật.

## 3.3. Cách chạy

1. Cài và mở n8n: `npx n8n` → http://localhost:5678.
2. Tạo credential:

   | Tên | Loại | Điền |
   |---|---|---|
   | `Gemini API key` | Header Auth | Name `x-goog-api-key`, Value: API key Gemini |
   | `Threads access token` | Query Auth | Name `access_token`, Value: token Threads |
   | `Google Gemini(PaLM) Api` | (cho Tutor Agent) | API key Gemini |

   Bộ v4 đọc key từ file `.env` (`THREADS_TOKEN`, `GEMINI_API_KEY`, `FB_PAGE_TOKEN`…), xem [toeic-mastery-main/n8n/README.md](../../toeic-mastery-main/n8n/README.md).
3. **Import from File** → chọn file JSON → mở các node gọi API, chọn credential → **Save**.
4. Chạy thử bằng **Manual Trigger** / **▶ Chạy ngay** trước khi bật lịch.

Prompt của từng node xem ở [2_Prompt_AI_Agents.md](../1_AI_Prompt_Engineering/2_Prompt_AI_Agents.md).
