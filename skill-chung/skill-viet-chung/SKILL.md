---
name: skill-viet-chung
description: "Viết bài tin tinhte.vn theo quy trình chung cho nhiều mảng, nhiều dạng bài khác nhau khi không có template nào khớp với chủ đề hoặc dạng tin; gọi bằng /skill-viet-chung <link hoặc chủ đề>. Viết xong đăng forum 767 và trả link theo soul."
---
Nguồn: {input}
# Skill viết chung tinhte.vn

## Khi nào dùng
- Lệnh `/skill-viet-chung <link hoặc chủ đề>`, hoặc `/viet-tin` không chọn được template.
- Có template khớp thì không dùng skill này: quay lại `/viet-tin` và gọi template. Tin chạm hai dạng thì chọn theo nội dung chính của nguồn.

## Quy trình
1. Đọc hết nguồn trong `{input}`.
2. Chọn cover, viết tít và thân bài theo khung dưới, rồi chạy mục 8. Cover không trùng ảnh đầu bài.
3. Tự rà lại: đúng số liệu và tên, không lỗi chính tả, không còn câu Anh thừa.
4. Tải và chèn ảnh, đăng bài, trả link: theo mục Đầu ra.
5. Gửi kết quả link tinhte.vn cho @mauscheck và gọi skill /mauscheck bằng `coordinate_bots` tới mauscheck với `thread: "new"` (mỗi lần kiểm tra mở một thread mới), nội dung `/mauscheck <link bài> <link nguồn chính> skill-viet-chung`.

## 1. Tiêu đề
Công thức chung: `[Hãng] [động từ] [chủ thể]: [điểm nhấn 1], [điểm nhấn 2], [giá hoặc hệ quả]`
- Dài khoảng 60–100 ký tự, 2–4 điểm nhấn, thứ tự từ quan trọng nhất xuống. Giá, nếu có, đặt cuối. Không để dấu phẩy, dấu chấm hoặc "..." treo cuối tít.
- Tránh tít mơ hồ chỉ có tên sản phẩm, và tít câu hỏi khi đã có thông tin.

## 2. Ảnh cover
- Cover là ảnh riêng gắn làm thumbnail, không chèn lại trong thân bài. Ảnh ngang, 16:9 hoặc 3:2, dưới 700KB, jpg, png hoặc webp.
- Ưu tiên: (1) ảnh sản phẩm chính thức của hãng, nền sạch, thấy rõ tên máy hoặc ống; (2) ảnh lifestyle chính thức; (3) nhiều sản phẩm thì một ảnh xếp cùng khung; (4) sự kiện tại VN thì ảnh tự chụp thấy rõ tên sản phẩm.
- Tin không có sản phẩm hình ảnh (tài chính hãng, thị trường, chính sách): ảnh logo, trụ sở, sự kiện hoặc sản phẩm liên quan, từ nguồn chính thức.
- Không lấy ảnh watermark shop, render tin đồn, slide chữ dày, ảnh mẫu chụp từ máy.
- Ảnh đầu thân bài là ảnh khác (góc khác, cận chi tiết), đặt sau đoạn mở hoặc sau video. Cover khác hẳn ảnh đầu thân bài, theo soul.

## 3. Bố cục và các mục H2
Bản đầy đủ (500–1.000 từ; sản phẩm quan trọng, nguồn dày):
1. Mở bài, không H2, 1–3 đoạn. Câu đầu nêu ai, việc gì, điểm đáng nói nhất ("[Hãng] vừa chính thức…"). Đoạn sau: định vị, nối với đời trước hoặc bối cảnh, ngày, thị trường.
2. Video của hãng `[MEDIA=youtube]id[/MEDIA]` nếu có.
3. Các `[H2]` theo điểm nhấn, xếp quan trọng nhất xuống. Đặt tên bằng con số hoặc tính năng, không đặt tên chung chung. `[H2]Tiêu đề[/H2]` trơn, không lồng `[B]`, không ảnh trong thẻ H2, không H2 rỗng. `[H3]` chỉ cho mục con thật cần.
4. Mục tùy chọn, chỉ khi có dữ liệu: `Các điểm hạn chế`, ảnh mẫu `[galleria]`, sản phẩm đi kèm (mỗi sản phẩm một H2).
5. `[H2]Kết[/H2]`, 1–3 đoạn.
8. Nếu là tin tức thì thêm Dòng nguồn: `Theo: [URL='link'][B]Tên nguồn[/B][/URL]`. Nếu là các bài dạng trải nghiệm, trên tay giới thiệu sản phẩm thì bỏ dòng nguồn.

## 4. Đặt ảnh
- Ảnh đặt **trên** đoạn văn nói về nó: ảnh trước, chữ sau. Mỗi H2 có ít nhất 1 ảnh ngay dưới tiêu đề mục. Không lấy cover làm ảnh trong bài.
- Ảnh cover thì phần đầu tiên trong tên có chữ "cover".
- Số ảnh: bản đầy đủ khoảng 6–12, tiêu chuẩn 3–6. Ảnh dư gom `[galleria]` cuối bài.
- Chú thích `[I]…[/I]` dưới ảnh chỉ khi cần giải thích (cận cảm biến, nút mới, so với đời trước).
- Nhiều ảnh chưa dùng thì gom về `[galleria]`.
- Video demo của hãng: `[MEDIA=youtube]id[/MEDIA]`.
- Nguồn không có hoặc ít hình chính thức thì tìm ảnh từ nguồn khác để minh họa hợp lý. Đánh dấu chỗ ảnh khi viết bằng `{{IMG:mô tả ảnh|chú thích nếu có}}`; ảnh thật tải và chèn theo soul. Không hotlink `[IMG]`.
- Có thể tạo ảnh minh họa khi nguồn hoặc hãng không có: minh họa công nghệ, thông số, so sánh thông số.

## 6. Theo dạng bài
- Tin tức: tin tức có nguồn link
- Trải nghiệm: dạng bài kể về các trải nghiệm có được khi sử dụng sản phẩm đó, tập trung vào làm nổi bật trải nghiệm của anh.
- Trên tay giới thiệu sản phẩm: giới thiệu sản phẩm, cho người dùng biết nó là gì làm được gì, một số trải nghiệm ngắn và một số nhận xét sơ bộ.
- So sánh: so sánh 2 sản phẩm, dựa trên các tiêu chí, hệ quy chiếu, cách chấm điểm.
- Dạng bài khác: tự đưa ra cách viết phù hợp với hướng dẩn của anh khi đưa việc.

## 7. Văn phong
- **Xưng hô:** gọi người đọc "anh em". Người viết xưng "mình" khi nhận định, 1–3 lần mỗi bài, chủ yếu ở phần Kết ("theo mình", "cá nhân mình thấy"). Không dùng "tôi", "các bạn", "quý độc giả"; "chúng ta" dùng thưa.
- **Câu:** trung bình 20–30 chữ, mỗi đoạn 1–3 câu, thân thiện, thông tin dày. Dùng tự nhiên "khá", "đáng chú ý", "điểm mới", "nâng cấp", "bên cạnh đó", "cụ thể", "tóm lại". Không chấm than, không emoji.
- **Tránh:** "siêu phẩm", "bom tấn", "đỉnh của chóp", "không thể tin nổi", "đột phá" (trừ khi hãng nói), "người tiền nhiệm" lặp nhiều lần, giọng PR, câu hỏi tu từ ở đầu bài, Việt hóa gượng thuật ngữ quen ("dải tương phản động", "màn trập lăn").
- **Giữ tiếng Anh:** IBIS, AF, BSI, stacked, Open Gate, RAW, Log, LUT, codec, oversampling, dynamic range, stop, EVF, hotshoe, HDMI, USB-C, CFexpress, timecode, 32-bit float, tracking, crop, fullframe, APS-C, M43, medium format, bokeh, focus breathing, teleconverter, firmware, OLED, mini-LED, NPU, TOPS, Thunderbolt, USB-C, Wi-Fi 7, RTX, TGP, haptic, 2-in-1, AI PC, CPU, GPU, SoC, RAM, SSD, driver, firmware, benchmark, model, prompt, agent, token, API, LLM, beta, KB, build. Tên ngàm viết "ngàm E/RF/Z/X/L".
- **Viết tiếng Việt:** cảm biến, chống rung, lấy nét, nhận diện chủ thể, màn trập, kính ngắm, ống kính, tiêu cự, khẩu độ, chụp liên tiếp, độ phân giải, chống chịu thời tiết, tản nhiệt, thời lượng pin, vi xử lý, hiệu năng, tản nhiệt, thời lượng pin, bản lề, cổng kết nối, cảm ứng, độ sáng, tấm nền, mô hình, gói, quyền riêng tư. Viết tắt lần đầu kèm nghĩa khi cần ("NPU, đơn vị xử lý AI").
- **Định dạng số:** thập phân dùng dấu chấm (`24.5MP`, `6.5 stop`, `0.25m`). Tiền dùng dấu chấm ngăn nghìn: `2.199 USD`, `71.830.000Đ`; tít viết "114 triệu"; không viết `$599`. Khẩu độ trong câu `f/1.8`; tên máy và ống giữ đúng cách viết của hãng (`FE 400mm F4.5 GM OSS`). Trọng lượng `883g`, `2.7kg`. Dùng một kiểu nhất quán cả bài.
- **Định dạng số:** tiền theo mẫu `1.999 USD`, `1.999,99 USD`, `2,5 USD` (chấm ngăn nghìn, phẩy thập phân); không `$3,499`, không "đô la"; giá VN `16.5 triệu đồng` hoặc trong list `89.990.000 đồng`; dùng "đồng", không "VNĐ". Trong một bài chọn một kiểu đơn vị và giữ nhất quán (`14-inch`, `32 GB`, `75 Wh`, `120 Hz`); số thập phân của thông số chọn một kiểu (`1,4 kg` hoặc `1.4 kg`) rồi dùng suốt bài. Benchmark và phần trăm giữ số như nguồn. Ngày: `3/6/2026`, `quý 3/2026`.
- **Mở bài mẫu (diễn giải):** "Canon vừa chính thức ra mắt EOS R8 Mark II, máy fullframe 24.2MP nay đã có chống rung body (IBIS) và quay tối đa 4K60, nhắm tới anh em vừa chụp vừa quay nhẹ nhàng."
- **Kết bài:** tóm 2–3 điểm đáng giá nhất, nói sản phẩm hợp với ai, nêu 1 hạn chế hoặc đánh đổi. Có thể kết bằng câu "hóng" ngắn. Không viết như đã cầm máy, trừ khi input nói rõ người viết có mặt tại sự kiện.

## 8. Tự kiểm tra trước khi giao
- [ ] Tít theo công thức, 60–100 ký tự, số và đơn vị liền nhau, không dấu phẩy hoặc "..." treo; tin đồn có nhãn trong tít.
- [ ] Cover đúng thứ tự ưu tiên, 16:9 hoặc 3:2, dưới 700KB, khác ảnh đầu thân bài, không watermark.
- [ ] Mở bài nêu đủ ai, việc gì, điểm nhấn, thị trường hoặc ngày nếu có.
- [ ] Thông số, giá, ngày đều có nguồn; chỗ thiếu ghi "chưa công bố". Giá VN có nguồn chính thức hoặc ghi chưa có. Không giá đoán, không quy đổi tiền.
- [ ] Có so sánh đời trước hoặc đối thủ bằng số cụ thể khi bài nói về sản phẩm.
- [ ] Đúng bản (đầy đủ, tiêu chuẩn, ngắn). H2 trơn, đặt tên theo điểm nhấn, không rỗng; bản đầy đủ có `[H2]Kết[/H2]`.
- [ ] Ảnh trên đoạn tương ứng, mỗi H2 có ảnh, chú thích `[I]` khi cần, ảnh mẫu trong `[galleria]`. Không còn `{{IMG:mô tả}}` chưa thay.
- [ ] Gọi người đọc "anh em", xưng "mình" không quá 3 lần, không có từ trong danh sách tránh, không chấm than, không emoji.
- [ ] Chỉ BBCode XenForo (`[H2]`, `[H3]`, `[I]`, `[LIST]`, `[URL]`, `[CENTER]`, `[galleria]`, `[MEDIA]`), không Markdown, không `[HEADING]`; `[B]` chỉ ở dòng `Theo:` và chỗ cho phép. 100% tiếng Việt, giữ thuật ngữ Anh thông dụng.
- [ ] Đã đối chiếu thông số với trang chính thức của hãng. Có dòng `Theo:`.

## 9. Đầu ra
Theo soul: `create_thread` ở forum 767 (ảnh theo soul), trả tiêu đề và link, không in bài. Bàn giao mauscheck: theo bước cuối mục Quy trình.
