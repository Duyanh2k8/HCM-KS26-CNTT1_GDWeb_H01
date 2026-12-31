# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:** Nguyễn Ngọc Duy Anh
- **Lớp:** HCM-KS26-CNTT1
- **Link repository:** https://github.com/Duyanh2k8/HCM-KS26-CNTT1_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/f76ce4d8-28a2-438b-bf18-3bdf540ac2af

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [X] Ảnh co giãn
- [X] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [X] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Mọi bề rộng: ảnh bị ép cao 300px nên méo tỉ lệ; ảnh nhỏ hơn khung bị phóng to, dễ mờ. | `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 1024px)` đặt trước `@media (min-width: 768)` | Từ 1024px: quy tắc 48% viết sau đè lên 31%, nên chỉ có 2 thẻ mỗi hàng thay vì 3 (lộ ra khi đã sửa lỗi 3). | Đưa khối 768px lên trước khối 1024px. |
| 3 | `@media (min-width: 768)` | Từ 768px: thiếu đơn vị `px` nên cả khối bị bỏ qua. Header vẫn xếp dọc, không có bố cục 2 thẻ ở 768–1023px. | `@media (min-width: 768px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 2 | ≈ 168 | Không cần cuộn trang |
| 768px | 2 | ≈ 331 | Không cần cuộn trang |
| 1280px | 3 | ≈ 357 | Không cần cuộn trang |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Chỗ sai: Ở 390px (dưới 768px):
- Khối thẻ hiển thị 2 thẻ mỗi hàng (thẻ đầu rộng khoảng 168px), trong khi yêu cầu là 1 thẻ.
- Header chưa xếp dọc: logo và menu vẫn nằm cùng một hàng.

Ở 768px và 1280px, số thẻ đúng yêu cầu (2 và 3).
