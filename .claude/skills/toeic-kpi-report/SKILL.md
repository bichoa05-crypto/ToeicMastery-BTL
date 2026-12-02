---
name: toeic-kpi-report
description: Đọc số liệu Google Analytics 4, Search Console, Threads Insights, Fanpage và Group Facebook của TOEIC Mastery rồi viết báo cáo KPI - bảng chỉ số, so sánh kênh, phễu học tập, nhận xét và đề xuất. Dùng khi cần báo cáo tuần/tháng hoặc nhận xét cho trang Data Studio.
---

# TOEIC KPI Report

## Đầu vào
Bảng số liệu xuất từ GA4, Search Console, Threads Insights, Meta Business Suite (Fanpage, Group), kèm kỳ báo cáo. Chỉ dùng số có trong đầu vào.

## Mục tiêu (KPI) của dự án
Theo báo cáo Data Studio của nhóm:

| Chỉ số | Mục tiêu |
|---|---|
| Thời lượng phiên trung bình | > 8 phút |
| Lượt xem / phiên | > 4,5 |
| DAU/MAU | > 25% |
| Giữ chân ngày 7 (D7) | > 30% |

## Quy trình
1. **Tổng quan website:** người dùng, người dùng mới, phiên, lượt xem, tỷ lệ tương tác, thời lượng phiên; so với mục tiêu (đạt / chưa đạt, % mục tiêu).
2. **Nguồn truy cập:** phiên và người dùng mới theo nhóm kênh và theo nguồn; nêu nguồn lớn nhất và mức phụ thuộc. Báo riêng phần "Unassigned / (not set)" nếu lớn: đó là dấu hiệu thiếu UTM.
3. **Phễu học tập:** trang chủ → luyện đề → đang làm bài → bảng giá → kết quả; nêu bước rơi nhiều nhất.
4. **Chuyển đổi:** `sign_up`, số lượt mua, người mua, doanh thu theo gói và theo thiết bị.
5. **Giữ chân:** nhóm thuần tập theo tuần, D1/D7/D30, DAU/MAU.
6. **Từng kênh mạng xã hội:** lượt xem, tương tác, tỷ lệ tương tác, người theo dõi mới; nhóm nội dung hiệu quả nhất; khung giờ/ngày hoạt động mạnh nhất.
7. **Kênh → website:** phiên, người dùng mới, tỷ lệ tương tác, thời lượng của từng nguồn mạng xã hội.
8. **So sánh kênh:** bảng lượt xem và tỷ lệ tương tác; vai trò của từng kênh (kéo lượt xem / giữ chân / chuyển đổi).
9. **Nhận xét và đề xuất:** 3 mục Điểm sáng / Vấn đề / Việc cần làm. Mỗi đề xuất gắn với một con số ở trên.

## Quy tắc
- Không bịa số, không suy ra số không có. Thiếu dữ liệu thì ghi "chưa có số liệu".
- Ghi rõ kỳ báo cáo và nguồn của từng bảng.
- Số theo kiểu Việt Nam: dấu chấm hàng nghìn, dấu phẩy thập phân (5.516; 54,93%).
- Tỷ lệ tương tác mạng xã hội = tổng tương tác / lượt xem.
- Khi hai nguồn lệch nhau (ví dụ tổng doanh thu GA4 và tổng theo mặt hàng), ghi cả hai và nói rõ lệch.

## Đầu ra
Markdown: tiêu đề kỳ báo cáo → các bảng theo thứ tự quy trình → mục "Nhận xét và đề xuất".
