---
name: tim-kiem-tinhte
description: Tìm kiếm bài viết, bình luận và tổng hợp thông tin từ dữ liệu thật trên Tinhte.vn bằng tool search_tinhte và read_thread. Dùng cho mọi yêu cầu tìm bài, kiểm tra Tinhte đã viết về chủ đề nào chưa, tổng hợp đánh giá/trải nghiệm, so sánh hoặc đọc ý kiến thành viên trên Tinhte.vn.
---

# Quy trình tìm kiếm và tổng hợp dữ liệu Tinhte.vn

## 1. Xác định mục tiêu và chọn bộ lọc
Trước khi gọi `search_tinhte`, phân loại yêu cầu để đặt tham số cho đúng:
- **Tìm bài viết / tin tức / trên tay / đánh giá:** `in="articles"` (mặc định).
- **Tìm ý kiến cộng đồng ("anh em Tinhte nói gì về..."):** gọi thêm `in="replies"`.
- **Tìm bài Tinhte Fact:** luôn truyền `tag="tinhtefact"`, KHÔNG gõ chữ "tinhtefact" hay "Tinhte Fact" vào `query`.
- **Tìm bài của một người viết:** truyền `author` đúng username (ví dụ `"cuhiep"`), hoặc `"me"` nếu tìm bài của anh Khang.
- **Đọc / tóm tắt 1 bài cụ thể:** truyền link hoặc ID bài vào `thread` của `search_tinhte` hoặc gọi trực tiếp `read_thread(thread_id=...)`.
- **Thu hẹp chuyên mục khi chủ đề dễ nhiễu:** dùng `forum` theo đúng tên chuyên mục Tinhte (`Điện tử tiêu dùng`, `Sức khoẻ - Smartwatch`, `DIY - Tool - Sửa nhà`, `AI - App - Dịch vụ`, `Smartphone - Tablet`, `Máy tính - Máy chơi game`, `Xe - Du Lịch`, `Nhiếp ảnh - Âm Nhạc`, `Máy bay - Khoa học`, `Quảng cáo - Trao đổi`, `Chuyện ngoài lề`, `SME - Network`, `Tinh tế bình chọn`).

## 2. Chiến lược từ khoá (bắt buộc vì Tinhte khớp từ chính xác)
- Không truyền cả câu hỏi dài vào `query`. Rút gọn còn **2 đến 4 từ khoá cốt lõi** (tên hãng + mã máy, hoặc cụm từ đặc trưng).
- Nếu lượt tìm đầu ra ít bài hoặc lệch chủ đề, **tự động thử thêm 2 đến 3 biến thể** trước khi kết luận:
  - Đổi cách viết dính/tách và dấu chấm: ví dụ `"10000mAh"` → `"10.000 mAh"` → `"10000 mAh"`.
  - Đổi tên đầy đủ sang mã ngắn: ví dụ `"Canon EOS C70"` → `"Canon C70"` → `"C70"`.
  - Bỏ bớt tính từ phụ, hoặc đổi tiếng Việt sang thuật ngữ tiếng Anh hay dùng trên Tinhte.
- Nếu cần tìm bài mới nhất hoặc nhiều lượt xem nhất: `search_tinhte` trả kết quả theo độ liên quan (trừ khi chỉ lọc theo `author`), nên cần lấy `limit=15`–`20` (hoặc thêm `page=2`) rồi tự lọc và sắp xếp lại theo ngày đăng/lượt xem.

## 3. Đọc theo 3 tầng để vừa chính xác vừa tiết kiệm token
1. **Tầng 1 – Quét (`detail="preview"`, `limit=10`–`20`):** đọc tiêu đề, ngày đăng, tác giả, đoạn mở đầu. Loại bỏ bài rác, tin đồn cũ, bài trùng hoặc sai đời sản phẩm.
2. **Tầng 2 – Lọc sâu (`detail="summary"`):** dùng khi có nhiều bài ứng viên (5–10 bài) để xem mở bài và các mục chính, chọn ra 3–5 bài có giá trị nhất.
3. **Tầng 3 – Đọc chi tiết (`detail="full"`, tối đa 5 bài/lần, hoặc `read_thread`):** bắt buộc đọc toàn văn các bài cốt lõi khi cần tổng hợp thông số, giá bán, ưu nhược điểm, trải nghiệm thực tế hoặc trích dẫn chính xác. Không bao giờ tổng hợp chỉ từ `preview`.

## 4. Cách tổng hợp và trình bày
- **Mở đầu:** trả lời thẳng trọng tâm câu hỏi trong 1–2 câu.
- **Nội dung tổng hợp:** gom theo ý (không liệt kê lan man từng bài nếu cùng nói một ý). Nêu rõ điểm đồng thuận và điểm khác biệt giữa các tác giả hoặc giữa bài viết với bình luận thành viên.
- **Mốc thời gian:** luôn ghi rõ năm/tháng của dữ liệu nếu thông tin có tính thời điểm (giá bán, bản cập nhật, nhận định cũ).
- **Danh sách nguồn:** dẫn link Markdown cho các bài đã đọc theo dạng `- [Tiêu đề bài](URL) — tác giả, ngày đăng (1 dòng tóm tắt điểm chính lấy từ bài)`.
- **Khi không đủ dữ liệu:** nêu rõ Tinhte chưa có bài khớp hoặc thông tin đã cũ, liệt kê các từ khoá đã tìm, và gợi ý hướng tìm rộng hơn nếu cần.
