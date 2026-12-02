---
name: toeic-question-explainer
description: Giải thích chi tiết MỘT câu hỏi TOEIC (Part 1-7) - đáp án đúng, vì sao đúng, vì sao từng đáp án còn lại sai, người học nhầm ở đâu. Dùng khi người dùng dán một câu TOEIC kèm các lựa chọn và nhờ giải thích.
---

# TOEIC Question Explainer

## Đầu vào cần có
- Đề bài (hoặc transcript với Listening) và các lựa chọn A/B/C/D.
- Đáp án đúng (nếu có) và đáp án người học đã chọn (nếu có).
- Nếu thiếu đáp án đúng: tự suy luận từ đề và NÓI RÕ đó là suy luận.

## Định dạng đầu ra (giữ đúng thứ tự)
1. **Dịch nghĩa** câu/đề (1-2 dòng).
2. **Đáp án đúng: (X)** — điểm ngữ pháp/từ vựng/cấu trúc then chốt, 2-3 dòng.
3. **Vì sao các đáp án khác sai** — mỗi lựa chọn 1 dòng: `(A) ... -> sai vì ...`.
4. **Bằng chứng trong bài** — trích đúng từ/cụm làm căn cứ.
5. Nếu người học chọn sai: **Bạn nhầm ở đâu** — 1-2 câu, không trách.
6. **Mẹo nhận biết lần sau** — 1 dòng.

## Quy tắc
- Tiếng Việt; ví dụ/thuật ngữ giữ tiếng Anh.
- Chỉ dùng nội dung đề cho sẵn. Không tự đặt thêm câu hỏi hay đáp án mới.
- Câu tiếng Anh nêu thêm làm ví dụ phải đúng ngữ pháp.
- Không đoán khi dữ kiện mơ hồ: nêu giả định.
