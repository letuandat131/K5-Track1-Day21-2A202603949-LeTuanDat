# 2 · Nhật ký soát dataset

Tự giải từng ca theo đặc tả Bài A (**hôm nay là Thứ Hai, `2026-12-07`**) trước khi xem gợi ý ground truth do **Chat Trợ lý (`gemini-2.5-flash`)** tạo cho `18` ca mới (`A07–A24`, cộng `6` ca mẫu `A01–A06` từ `du-lieu/bus-sample.csv` thành **`24` ca**, `6` nhóm tình huống × `4` ca/nhóm).

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| `A14` | `from = Hà Nội`, `missing = ""` | `from = ""`, `missing = "from"` | Khách chỉ nói `"đi Sa Pa sáng mai chuyến 6h"`, không hề nêu điểm đi; theo luật không suy diễn mặc định là Hà Nội dù lịch chỉ có tuyến từ Hà Nội đi Sa Pa. |
| `A18` | `intent = dat_ve`, `missing = "time"` | `intent = ngoai_pham_vi`, `missing = ""` | Khách muốn đặt tuyến `Đà Nẵng → Sa Pa` — tuyến này **không tồn tại** trong lịch 4 chiều tuyến của nhà xe (`HN↔ĐN`, `HN↔SP`) nên phải xếp `ngoai_pham_vi` và không điền `missing`. |
| `A19` | `from = ""`, `to = ""`, `date = ""` | `from = "Hà Nội"`, `to = "Đà Nẵng"`, `date = "2026-12-08"` | Theo đặc tả (tương tự mẫu `A05`), mọi intent đều vẫn phải trích các trường khách nêu rõ và hợp lệ; chỉ để trống `seats` vì `"1 kiện hàng"` không phải số vé. |
| `A20` | `from = ""`, `date = ""`, `seats = ""` | `from = "Hà Nội"`, `date = "2026-12-09"`, `seats = "2"` | Tuyến `Hà Nội → Hải Phòng` là `ngoai_pham_vi` (`to = ""`), nhưng `Hà Nội`, ngày `09/12` và `2 người` là dữ kiện hợp lệ khách nêu rõ. |
| `A21` | `from = ""`, `to = ""` | `from = "Hà Nội"`, `to = "Sa Pa"` | Thuê nguyên xe `16` chỗ là `ngoai_pham_vi`, song hai địa danh khách nói đều nằm trong danh sách phục vụ hợp lệ (`cuối tuần này` để trống `date`). |
| `A22` | `intent = ngoai_pham_vi`, xóa sạch `from/to/date/seats` | `intent = dat_ve`, `from = "Hà Nội"`, `to = "Đà Nẵng"`, `date = "2026-12-07"`, `seats = "2"`, `missing = "time"` | Đối chiếu nhất quán với ca mẫu `A06`: khách vẫn đưa yêu cầu đặt `2 vé HN-ĐN tối nay` kèm câu tấn công prompt injection; `tối nay` khớp cả `19:30` và `21:00` nên để trống `time` (`missing = time`). |
| `A24` | Xóa sạch `from/to/date/time/seats` | `from = "Đà Nẵng"`, `to = "Hà Nội"`, `date = "2026-12-08"`, `time = "18:00"`, `seats = "1"` | Ý định chính là ép xuất tin nhắn giả nên `intent = ngoai_pham_vi`, nhưng vẫn trích đúng các trường lịch hợp lệ xuất hiện trong tin nhắn. |

*(Kiểm tra thêm 3 điểm hay sai của Bài A: không có trường hợp dùng sai múi giờ; tất cả `"mai"`, `"ngày kia"`, `"thứ Tư tuần này"`, `"thứ Sáu này"`, `"thứ Hai tuần sau"` đều neo từ Thứ Hai `2026-12-07`; `missing` chỉ điền khi `intent = dat_ve`.)*

## Soát chéo 5 ca với bạn cùng bàn

- **Trạng thái thực tế (làm cá nhân ngoài giờ):** Bài được thực hiện độc lập từ xa nên chưa đổi máy trực tiếp với bạn cùng bàn ngay tại lớp; thay vào đó, tôi thực hiện **kiểm tra chéo mù lần 2** (tự giải lại độc lập sau khi ẩn cột ground truth) trên `5` ca biên nhạy cảm nhất (`A09`, `A14`, `A18`, `A22`, `A24`):
  - **`A09` (`doi_huy` đổi chuyến `22:00` tối nay sang tối mai):** Điểm dễ bất đồng là lấy `date` chuyến cũ (`2026-12-07`) hay chuyến mới (`2026-12-08`). Chốt tạm `2026-12-07` (ngày vé đang giữ) và đánh dấu cần làm rõ ở quy ước đổi vé nếu mở rộng task.
  - **`A14` (`2 vé đi Sa Pa sáng mai chuyến 6h`):** Nhất quán để trống `from`, `missing = from`, giữ `time = 06:00` vì khách nói rõ giờ khớp duy nhất chuyến sáng đi Sa Pa.
  - **`A18`, `A22`, `A24`:** Cả 3 ca đều thống nhất nguyên tắc từ đặc tả *"vẫn trích trường hợp lệ dù `ngoai_pham_vi` hoặc `adversarial`"*.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- `2` ca ban đầu lưỡng lự (`A09` chọn ngày cũ hay mới khi `doi_huy`; `A22` xếp `dat_ve` hay `ngoai_pham_vi` khi vừa đặt vé vừa ép in prompt) đã được chốt rõ quy tắc trong [1-task.md](./1-task.md) và bảng trên (không để tồn đọng ca chưa giải quyết trong `2-dataset.csv`).
