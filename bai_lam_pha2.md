# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Nguyễn Phước Lê Vinh
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/18eb7b70-f35a-48a6-8e3f-edb7b765a7c9

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [ x] Ảnh co giãn
- [ x] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [ x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [ x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |height: 300px; (đi cùng width: 100%;) trong quy tắc img. |ở mọi bề rộng từ 320px đến 1400px, ảnh bị ép cao 300px và rộng bằng khung chứa, nên bị kéo dẹt hoặc kéo dài. Ảnh nhỏ cũng bị phóng to. Nếu dùng cùng style.css, .hero-img và .card-img img vẫn giữ height: auto do độ ưu tiên cao hơn, nên lỗi chỉ thấy ở các ảnh khác. | img { max-width: 100%; height: auto;
}|
| 2 |@media (min-width: 768) { |cả khối bên trong bị bỏ qua. Từ 768px trở lên, chữ và ảnh trong .hero vẫn xếp dọc, ảnh vẫn rộng 100%, và thẻ vẫn 1 thẻ mỗi hàng. | @media (min-width: 768px) {|
| 3 |flex-basis: 33.33%; |lỗi này chỉ lộ ra sau khi sửa lỗi 2. Từ 768px trở lên, mỗi hàng chỉ có 2 thẻ, thẻ thứ 3 rớt xuống dòng và bên phải bị trống. Lý do là 3 × 33.33% đã gần bằng 100%, cộng thêm 2 khoảng gap: 1.25rem thì vượt quá chiều rộng hàng. | .card { flex-basis: 31%;
}|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |5 |233.95 | không|
| 768px | 5|233.95 |không |
| 1280px |5 | 	233.95| không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Xin lỗi thầy Sang em không biết làm T-T.
