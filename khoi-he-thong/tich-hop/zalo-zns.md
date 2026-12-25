# 4.10.7. Zalo ZNS

**Zalo ZNS** gửi tin xác nhận đơn hàng **thẳng vào Zalo của khách**, dựa trên số điện thoại khách để lại lúc đặt.

**Vì sao nên dùng?** Nhiều khách ít mở email, thư xác nhận lại dễ rơi vào mục Spam. Tin Zalo hiện ngay trên điện thoại, khách yên tâm là đơn đã thành công và đỡ phải gọi hỏi bạn.

> **Đường dẫn:** Menu bên trái > **Cài đặt** > **Đơn hàng & bán hàng** > **Thông báo xác nhận đơn hàng**, kéo xuống khung **Zalo ZNS**

> **Tìm trong "Tích hợp" không thấy?** Đúng vậy. Phần này nằm chung trang với email xác nhận đơn, vì cả hai cùng làm một việc là báo cho khách khi đơn thành công.

> **Lưu ý:** Tính năng này mặc định đang tắt, và có thể chưa có trên website của bạn. Nếu không thấy khung **Zalo ZNS**, hoặc khung ghi "Phần gửi tin chưa được cài đặt", hãy liên hệ đơn vị triển khai.

> 📷 *[Cần chụp màn hình: khung Zalo ZNS trong trang Thông báo xác nhận đơn hàng, che các ô khoá]*

## Đọc trước khi quyết định bật

> **Khoá truy cập (Access Token) của Zalo chỉ sống khoảng một giờ, và hệ thống không tự gia hạn.** Khoá hết hạn thì tin ngừng gửi cho tới khi bạn dán khoá mới. Khi đó không có thông báo nào gửi cho bạn.

Với cách hoạt động hiện tại, bạn **không nên coi Zalo là kênh báo khách duy nhất**. Hãy luôn giữ email xác nhận đang bật, và trao đổi với đơn vị triển khai nếu muốn gửi tin đều đặn cả ngày.

Ngoài ra:

* **Mỗi tin đều mất phí**, trừ vào số dư tài khoản Zalo của bạn.
* **Không gửi được nội dung tự do.** Chỉ gửi được mẫu tin Zalo đã duyệt.
* **Khách chặn tài khoản Zalo của bạn thì không nhận được tin.** Đây là quyền của khách, không phải lỗi hệ thống.

## Cần chuẩn bị gì?

Ba thứ, đều làm bên phía Zalo:

1. **Official Account** (tài khoản Zalo của doanh nghiệp) đã xác thực.
2. **Mẫu tin** xác nhận đơn hàng đã được Zalo duyệt.
3. **Access Token** — mã khoá để website gửi tin thay bạn.

## Tin được gửi khi nào?

Tin gửi đi **ngay khi đơn thu được tiền**. Các trạng thái được tính là đã thu tiền hiện sẵn ở dòng **Gửi khi nào**, bạn không phải chọn.

* Mỗi đơn chỉ nhận **đúng một tin**.
* Đơn mới đặt chưa trả tiền, đơn đặt cọc và đơn chuyển khoản chưa xác nhận đều **chưa gửi**.
* Đơn không có số điện thoại thì không gửi.

## Các bước cài đặt

### Bước 1: Dán khoá

Dán **Access Token** lấy từ Zalo. Ô **Refresh Token** hiện chỉ để lưu lại cho khỏi thất lạc, hệ thống chưa dùng tới.

Nhấn **Lưu cài đặt**.

### Bước 2: Bật chế độ chạy thử

Tích **Chế độ chạy thử** rồi lưu. Khi bật ô này, tin chỉ tới các số đã đăng ký thử nghiệm với Zalo, nên bạn không lỡ gửi nhầm cho khách thật.

### Bước 3: Chọn mẫu tin

1. Nhấn **Cập nhật danh sách mẫu tin**. Nút này chỉ chạy đúng khi bạn **đã lưu** Access Token.
2. Chọn mẫu ở ô **Mẫu tin xác nhận đơn**.

Nên chọn mẫu không có ghi chú trạng thái phía sau tên. Mẫu còn chờ duyệt thì Zalo sẽ từ chối gửi.

### Bước 4: Điền tham số mẫu tin

Mẫu tin có những chỗ trống như tên khách, mã đơn. Ở phần **Tham số mẫu tin**, bạn chỉ cho hệ thống biết điền gì vào từng chỗ, bằng các mã ngắn:

| Mã ngắn | Được thay bằng |
| --- | --- |
| `[booking_code]` | Mã đơn hàng |
| `[customer_name]` | Tên khách hàng |
| `[service_name]` | Tên dịch vụ đã đặt |
| `[created_at]` | Ngày tạo đơn |
| `[start_date]` | Ngày bắt đầu / khởi hành |
| `[end_date]` | Ngày kết thúc |
| `[total]` | Tổng tiền |
| `[paid]` | Đã thanh toán |
| `[remain]` | Còn phải trả |
| `[guests]` | Số khách |
| `[phone]` | Số điện thoại khách |
| `[email]` | Email khách |
| `[site_name]` | Tên website |

Hệ thống đoán sẵn một số ô, bạn chỉ cần kiểm lại. Có thể gõ lẫn chữ thường, ví dụ: `Đơn [booking_code] của [customer_name]`.

> 📷 *[Cần chụp màn hình: phần "Tham số mẫu tin" đã điền mã ngắn, thấy nút "Gửi thử"]*

### Bước 5: Gửi thử

1. Nhập **Số điện thoại nhận tin thử**, gõ số Việt Nam bình thường.
2. Nhấn **Gửi thử**, đồng ý ở hộp thoại hỏi lại, rồi mở Zalo kiểm tra.
3. Tin đúng ý thì nhấn **Lưu cài đặt**. Gửi thử thành công **không có nghĩa là đã lưu** mẫu tin và tham số.

Tin thử lấy dữ liệu của đơn hàng gần nhất. Đây là **tin thật và bị trừ tiền** như tin thường.

### Bước 6: Chạy chính thức

1. **Bỏ tích "Chế độ chạy thử".** Quên bước này thì khách thật không nhận được tin nào.
2. Tích **Bật gửi ZNS?**.
3. Nhấn **Lưu cài đặt**.

## Lưu ý & xử lý sự cố

**Khách không nhận được tin. Kiểm tra theo thứ tự:**

1. Access Token còn hạn không? Đây là nguyên nhân hay gặp nhất. Lấy khoá mới, dán vào, lưu rồi nhấn **Gửi thử**.
2. Đã bỏ tích **Chế độ chạy thử** chưa?
3. Đã tích **Bật gửi ZNS?** và chọn mẫu tin chưa?
4. Đơn đã ở trạng thái thu được tiền chưa, có số điện thoại không?
5. Tài khoản Zalo của bạn còn số dư không?

**Báo "Access Token không dùng được".** Khoá đã hết hạn hoặc dán thiếu. Vào Zalo lấy khoá mới rồi dán lại.

**Báo mẫu tin không còn trong danh sách.** Mẫu có thể đã bị xoá hoặc bị từ chối bên Zalo. Hãy chọn mẫu khác.

**Khoá hết hạn đúng lúc có đơn thì sao?** Đơn và tiền của khách không bị ảnh hưởng, chỉ thiếu tin Zalo. Hệ thống không có nút gửi lại tin cho từng đơn, nên bạn hãy tự nhắn cho khách nếu cần.

**Làm sao biết tin có đang gửi đều không?** Sau khi bật, mở [Hướng dẫn cài đặt](../huong-dan-cai-dat.md), phần **Tin Zalo xác nhận đơn (ZNS)**. Hệ thống cảnh báo khi 3 ngày qua có đơn đã thanh toán mà không tin nào được gửi.

**Trong Kho Ứng Dụng thấy ô Zalo ZNS ghi "Chưa kích hoạt".** Bạn không cần thao tác ở đó. Việc bật, tắt nằm ở ô **Bật gửi ZNS?** trong trang này.

## Xem thêm

* [4.10. Tích hợp](../tich-hop.md)
* [4.10.4. Thông báo qua Telegram / Discord](thong-bao-telegram-discord.md) — báo cho **bạn** khi có đơn, còn ZNS báo cho **khách**
* [4.9. Cài đặt](../cai-dat.md)
* [Hướng dẫn cài đặt](../huong-dan-cai-dat.md)
