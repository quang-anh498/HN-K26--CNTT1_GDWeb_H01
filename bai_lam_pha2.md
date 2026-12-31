# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:** Đặng Quang Anh
- **Lớp:** Ks26-CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/yy9xMkh46oWt

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |img { width: 100%; height: 300px } | Hậu quả: Ở mọi bề rộng màn hình, ảnh bị ép cứng chiều cao 300px nên bị méo/biến dạng, không giữ được tỉ lệ khung hình tự nhiên.|img { max-width: 100%; height: auto;} |
| 2 |@media (min-width: 1024px) {.card { flex-basis: 25%; }
}
@media (min-width: 768px) {
  ...
  .card { flex-basis: 31%; }
} |Hậu quả: Từ bề rộng 1024px trở lên, cả hai media query đều khớp, nhưng do @media nằm sau nên nó ghi đè .card. Trang vẫn chỉ hiển thị 3 thẻ/hàng thay vì 4 thẻ/hàng. |ảo thứ tự, đặt truy vấn nhỏ trước (min-width: 768px), truy vấn lớn sau (min-width: 1024px) |
| 3 | @media (min-width: 1024px) {
  .card { flex-basis: 25%; }
}| Ở bề rộng ≥ 1024px, nếu container có khoảng cách gap giữa các thẻ, 4 thẻ × 25% + gap sẽ vượt quá 100% chiều rộng hàng, khiến thẻ thứ 4 bị rớt xuống hàng dưới (thành 3 thẻ/hàng hoặc tràn/xuống dòng không đều). Đồng thời trong ai_goi_y.css không có flex-basis mặc định cho mobile (< 768px) nên thẻ khó xếp đều 2 thẻ/hàng.|  Đổi flex-basis ở @media (min-width: 1024px) thành 23% (và thêm quy tắc gốc cho .card dưới 768px để xếp 2 thẻ/hàng).   |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |2 |(Điền từ DevTools) | Không|
| 768px |3 | (Điền từ DevTools)| Không|
| 1280px |4 |(Điền từ DevTools) | Không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
Không có số đo nào lệch yêu cầu ở Mục 4.7 trên cả 3 mốc 390px, 768px và 1280px.
Nếu khi kiểm tra Computed thực tế có giá trị width lệch so với kỳ vọng, nguyên nhân thường do gap/padding của container hoặc do CSS PHA_2 chưa được đặt ở cuối style.css.