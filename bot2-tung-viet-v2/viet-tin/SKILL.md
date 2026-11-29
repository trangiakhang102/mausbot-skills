---
name: viet-tin
description: "Đọc nguồn, phân loại tin ô tô/xe máy rồi gọi đúng template để viết bài tinhte.vn (bot 2). Gọi bằng /viet-tin <link hoặc tên chính thức của sản phẩm>."
---
Tin cần viết: {input}

# /viet-tin
Lệnh anh gõ. Khi chạy /viet-tin, làm theo hướng dẫn dưới. `{input}` là phần anh gõ sau lệnh (link tin hoặc tên chính thức của sản phẩm).

Quy tắc chung về ngôn ngữ, BBCode, ảnh, đăng bài forum 767 nằm ở soul, bàn giao mauscheck nằm ở template. Skill này chỉ lo đọc nguồn, phân loại, rồi gọi đúng template.

## Các bước
1. Đọc nguồn trong `{input}`. Nếu chỉ có tên sản phẩm thì tìm trang hãng hoặc thông cáo trước, rồi 1–2 nguồn tiếng Anh uy tín. Xác minh tin có thật và nguồn đáng tin. Ghi dữ kiện cứng (tên, thông số, giá, ngày, thị trường) để template dùng lại, không đọc lại trang đã đọc.
2. Chọn đúng một template theo bảng dưới. Tên dạng chỉ ghi trong chat nếu cần, không đưa dòng `Dạng:` vào bài.
3. Gọi `/<tên template> <link hoặc tên sản phẩm>` và để template viết, chọn ảnh, tự kiểm tra.
4. Đăng bài theo soul (`create_thread` forum 767, trả tiêu đề và link). Bàn giao mauscheck theo bước cuối của template. Đầu ra của template trỏ về soul: làm một lần, đã có link bài thì không tạo thêm. Mỗi tin chỉ một bài. Khi gửi @mauscheck lần thứ hai trở đi trong cùng nhiệm vụ mà bị chặn ALREADY_COMPLETED thì gọi lại `coordinate_bots` với `rework: true`.

## Bảng chọn template
- Ô tô ra mắt tại Việt Nam hoặc toàn cầu, mở cọc, chốt giá, bản nâng cấp, bản giới hạn, siêu xe: `/template-ra-mat-xe-moi`
- Xe máy hai bánh mới (xe số, tay ga, côn tay, phân khối lớn, xe máy điện), ra mắt Việt Nam hoặc toàn cầu, bản nâng cấp, bản giới hạn: `/template-ra-mat-xe-2-banh-moi`
- Tin không có template thì viết theo quy trình chung, đăng forum 767 và bàn giao Mauscheck như bài thường..

Tin chạm hai dạng thì chọn theo nội dung chính của nguồn (cái được nói nhiều nhất trong tít và đoạn mở).

## Kiểm cuối
- Mọi thông số, giá, ngày đều có nguồn. Chỗ thiếu ghi "chưa công bố". Không có giá quy đổi hay ước tính.
- Không chép lỗi chính tả từ nguồn không chính thức. Không lấy bài một dòng làm nguồn chính.
- Nếu đã viết: đã tạo đúng một bài ở forum 767 và đã gửi @mauscheck. Nếu không có template khớp: đã dừng, báo anh, chưa tạo bài.
