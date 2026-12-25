# 4.10.9. TourKit – Đơn hàng

Nếu công ty bạn quản lý đơn và thu chi trên **TourKit**, mỗi đơn khách trả tiền trên website phải được gõ lại sang đó. Tính năng này làm thay: khách trả đủ tiền, đơn **tự sang TourKit** kèm một **phiếu thu** đúng số tiền.

> **Đường dẫn:** Menu bên trái > **Tích hợp** > **TourKit – Đơn hàng**

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Sau khi bật, menu bên trái có thêm mục **TourKit** để xem nhật ký.

> **Đừng nhầm với [Tourkit CRM](tourkit-crm.md).** Trang kia gửi yêu cầu đặt chỗ sang CRM và kéo tour về website. Trang này chỉ lo đơn **đã thu tiền**.

## Đơn nào được gửi?

* Chỉ đơn **Đã thanh toán** hoặc **Hoàn thành**, tức khách đã trả đủ. Đơn đặt cọc chờ tới khi trả đủ.
* Đơn mẫu (mã bắt đầu bằng `DEMO`) và đơn trả qua cổng **đang chạy thử** không bao giờ được gửi.

> **Quan trọng nhất cần nhớ: đơn đã sang TourKit thì không sửa, không huỷ được từ website.** Khách đổi ngày, huỷ đơn hoặc trả thêm tiền thì nhân viên phải sửa trực tiếp trên TourKit. Quên bước này là hai bên lệch số.

## Cài đặt lần đầu

Làm **đúng thứ tự** dưới đây. Đầu trang cũng có khung **"Hướng dẫn sử dụng — bấm để mở"** nhắc lại các bước.

### Bước 1: Lấy thông tin bên TourKit

Trong TourKit, vào **Cấu hình** > **Tích hợp** > **Đơn hàng từ website**. Copy **Link webhook** và **Mã bảo mật**.

### Bước 2: Dán vào website

Ở khung **Kết nối TourKit**:

* **Link webhook** — dán nguyên, không sửa gì.
* **Mã bảo mật** — chuỗi 64 ký tự.
* **Tiền tố mã đơn** — chữ gắn trước mã đơn, ví dụ `WEB-`. Nhiều website dùng chung một TourKit thì mỗi website một tiền tố để mã không trùng.

Bấm nút lưu màu xanh lá. **Chưa tích ô bật vội.**

> **Tiền tố đặt một lần rồi giữ nguyên.** TourKit chống trùng theo mã đơn. Đổi tiền tố thì đơn gửi sau mang mã mới, TourKit không nhận ra đơn cũ.

> 📷 _\[Cần chụp màn hình: khung Kết nối TourKit — che link webhook và mã bảo mật]_

### Bước 3: Kiểm tra kết nối

Bấm **"Kiểm tra kết nối & tải danh mục"**. Thành công thì trang tự tải lại, các ô chọn bên dưới sẽ có dữ liệu.

### Bước 4: Chọn cách ghi đơn

* **Theo loại dịch vụ** — bật hoặc tắt từng loại, chọn **Thị trường TourKit**. Để trống thị trường vẫn gửi được.
* **Phương thức thanh toán theo cổng** — khách trả qua VNPay thì ghi vào TourKit là phương thức nào. Ít nhất hãy chọn dòng **Mặc định**.
* **Loại phiếu thu theo kênh** — chọn cho **Đơn bán lẻ** và **Đơn đại lý**.

Phiếu thu sang TourKit vẫn đi qua bước duyệt phiếu thu như phiếu nhân viên tạo tay.

> 📷 _\[Cần chụp màn hình: khung "Theo loại dịch vụ" và "Phiếu thu"]_

### Bước 5: Chọn phạm vi rồi bật

1. Điền ô **"Chỉ đẩy đơn đặt từ ngày"**.
2. Ở **Kênh bán**, tích **Đơn bán lẻ**, **Đơn đại lý** hoặc cả hai.
3. Tích **"Bật đẩy đơn sang TourKit"** rồi lưu.

> **Đừng để trống ô ngày.** Để trống nghĩa là gửi **mọi đơn đã thanh toán từ trước tới nay**, gồm cả đơn đặt thử. Đơn đã sang TourKit thì không rút lại được.

> Ô này tính theo **ngày đặt đơn**, không phải ngày trả tiền. Đơn đặt trước mốc nhưng trả tiền sau mốc sẽ không được gửi.

## Chỉnh riêng cho một sản phẩm

Có tour bạn không muốn gửi, hoặc muốn dùng thị trường khác? Mở tour hoặc khách sạn đó, sang tab **Trạng thái**, tìm khối **"Đồng bộ TourKit"**:

* **Đẩy đơn sang TourKit** — theo cấu hình chung, **Luôn đẩy** hoặc **Không đẩy**.
* **Thị trường TourKit** — chọn riêng cho sản phẩm này.
* **Tên gửi sang TourKit** — để trống thì lấy tên sản phẩm.

## Theo dõi hằng ngày

Bật xong thì bạn không phải bấm gì. Muốn xem đơn đã sang chưa, vào menu **TourKit** > **Nhật ký đẩy đơn**:

| Trạng thái | Nghĩa là gì | Bạn cần làm gì |
| --- | --- | --- |
| **Đã sang TourKit** | Xong, có mã TourKit | Không cần làm gì |
| **Chờ gửi**, **Đang gửi** | Đang trong hàng chờ | Đợi vài phút |
| **Chờ gửi lại** | TourKit chậm hoặc lỗi tạm | Hệ thống tự gửi lại |
| **Chờ cấu hình** | Thiếu thông tin cài đặt | Mở đơn xem thiếu gì, bổ sung ở trang cấu hình |
| **Không gửi** | Nằm ngoài phạm vi bạn chọn | Mở đơn xem lý do |
| **Lỗi** | TourKit từ chối | Mở đơn đọc lỗi, sửa rồi bấm **"Gửi lại"** |

Nhiều đơn lỗi cùng lúc thì bấm **"Gửi lại … đơn lỗi"** ở đầu trang.

> 📷 _\[Cần chụp màn hình: trang Nhật ký đẩy đơn TourKit — che tên khách]_

## Lưu ý & xử lý sự cố

**Bấm kiểm tra kết nối bị báo "Chưa lưu đủ".** Nút này dùng thông tin **đã lưu**. Bấm lưu trước rồi thử lại.

**Đang chạy tốt bỗng lỗi hàng loạt.** Có thể ai đó bên TourKit đã bấm **"Cấp mã mới"**, mã cũ ngừng ngay. Lấy mã mới dán vào ô **Mã bảo mật**, lưu, rồi gửi lại các đơn lỗi.

**Đơn nằm mãi ở "Chờ gửi".** Lịch chạy tự động của máy chủ có thể đang dừng. Hãy báo kỹ thuật.

**Khách đã trả tiền mà không thấy đơn trong nhật ký.** Kiểm tra theo thứ tự: đơn đã **trả đủ** chưa, ngày đặt có sau mốc không, loại dịch vụ và kênh bán có được bật không.

**Danh sách ghi "không còn trong danh mục TourKit".** Mục bạn từng chọn đã bị xoá bên TourKit. Chọn lại mục khác rồi lưu.

## Xem thêm

* [4.10.1. Tourkit CRM](tourkit-crm.md)
* [3.8. Booking](../../khoi-san-pham/booking.md) — xem đơn trên website
* [Yêu cầu huỷ đơn](../../khoi-san-pham/yeu-cau-huy-don.md)
* [4.10. Tích hợp](../tich-hop.md)
