# 3.8. Booking

Mục **Quản lý đơn hàng** (Booking) là **trung tâm điều hành** của cả website.

Mọi thứ khách đặt — phòng khách sạn, tour, vé máy bay, vé sự kiện — đều tự động chảy về đây, gom chung vào một danh sách. Bạn không phải mở từng module để xem có ai đặt gì không: chỉ cần mở mục này là biết hôm nay bán được bao nhiêu, ai đã trả tiền, ai còn nợ, đơn nào cần xử lý gấp.

Nếu mỗi ngày bạn chỉ có thời gian mở đúng một màn hình, hãy mở màn hình này.

> **Đường dẫn:** Menu bên trái > **Quản lý đơn hàng**

Đây là một mục **đứng riêng, không có menu con**. Nhấn vào là vào thẳng danh sách đơn hàng.

Ngay bên dưới nó, bạn có thể thấy thêm hai mục liên quan:

- **[Yêu cầu huỷ đơn](yeu-cau-huy-don.md)** — đại lý xin huỷ đơn đã trả tiền, chờ bạn duyệt.
- **[Tiền về bất thường](tien-ve-bat-thuong.md)** — tiền đã về nhưng hệ thống không ghi được vào đơn (chỉ Quản trị viên thấy).

> **Nếu bạn không thấy mục này trong menu:** tài khoản của bạn chưa được cấp quyền xem đơn hàng — hãy liên hệ quản trị viên của đơn vị bạn.

## a. Chỉ số thống kê nhanh

Các **thẻ màu ở phía trên cùng** cho bạn bức tranh toàn cảnh chỉ trong 3 giây, không cần đọc bảng:

- **Tổng đơn** — tổng số đơn hàng đã phát sinh.
- **Chờ xử lý** — **con số cần nhìn đầu tiên mỗi sáng**. Đây là các đơn chưa thanh toán hoặc đang xử lý, khách còn chờ bạn. Con số này càng để lâu, khách càng dễ hủy và đi đặt chỗ khác.
- **Hoàn thành & Đã hủy** — kết quả kinh doanh: bao nhiêu đơn đã chốt được (gồm cả đơn đã thanh toán và đã xác nhận), bao nhiêu đơn bị mất.
- **Đang giữ chỗ** — các đơn đang giữ chỗ nhưng chưa trả tiền. Hết giờ giữ mà chưa thanh toán, hệ thống tự huỷ và trả chỗ.
- **Đặt qua link CTV** — số đơn đến từ link giới thiệu của cộng tác viên. Thẻ này chỉ có trên website dùng tính năng cộng tác viên.

> **Mẹo:** Nếu số **"Đã hủy"** tăng bất thường trong vài ngày, hãy xem lại: có phải đơn bị hủy do bạn phản hồi quá chậm không? Con số này thường là lời cảnh báo sớm.

![](../.gitbook/assets/pg107-0.png)

Phía dưới là hàng **tab theo loại dịch vụ** (Tất cả, Tour, Khách sạn, Vé máy bay…), mỗi tab kèm số đơn. Nhấn vào một tab để chỉ xem đơn của loại đó.

## b. Thông tin chi tiết đơn hàng

Bảng **Danh sách Booking** phía dưới chứa mọi dữ liệu bạn cần để xử lý một đơn:

- **Mã đơn & Dịch vụ** — cho biết khách đặt loại hình gì (*Hotel*, *Flight API*, tour…) và thời gian sử dụng dịch vụ. Mã đơn là thứ bạn nên đọc cho khách khi gọi điện xác nhận. **Nhấn vào mã đơn** để mở cửa sổ chi tiết.
- **Khách hàng** — tên, email và số điện thoại để liên hệ.
- **Người đặt** — ai đã đặt đơn. Nhãn **"Khu đại lý"** nghĩa là đại lý đặt hộ khách; nhãn **"CTV"** nghĩa là khách đến từ link của cộng tác viên.
- **Thanh toán** — 3 con số quan trọng nhất: **Tổng tiền**, số **Đã thanh toán**, và số **Còn lại** cần thu. Hãy nhìn cột **"Còn lại"** trước khi cho khách sử dụng dịch vụ.
- **Trạng thái** — gồm 2 loại thông tin: tiến độ thanh toán (*Chưa thanh toán*, *Offline Payment*…) và tình trạng đơn (*Đang xử lý*, *Đã hủy*).

> **Lưu ý về "Offline Payment":** nghĩa là khách chọn **trả tiền ngoài website** — chuyển khoản tay, hoặc trả tiền mặt tại văn phòng. Hệ thống **không tự biết** khách đã trả hay chưa. Bạn phải tự kiểm tra tài khoản ngân hàng rồi vào đây cập nhật trạng thái. Nếu quên, sổ sách của bạn sẽ lệch với thực tế.

> **Thấy nhãn đỏ có chữ "CẦN XỬ LÝ" thì làm trước tiên.** Nhãn này nghĩa là khách đã trả tiền nhưng hệ thống chưa đặt được dịch vụ, hoặc mới giao được một phần. Tương tự, khung đỏ phía trên bảng báo có đơn vé máy bay yêu cầu huỷ cũng cần xem ngay.

![](../.gitbook/assets/pg108-0.png)

**Nút "Hành động" ở cuối mỗi dòng** cho bạn làm việc với đúng đơn đó. Tùy loại dịch vụ và tình trạng đơn, bạn sẽ thấy các lựa chọn như **Chi tiết**, **Cập nhật thanh toán**, **Xem email mẫu**, **Xác nhận Thanh toán** hoặc **Hủy đơn**. Lựa chọn nào không hiện nghĩa là đơn đó không dùng được.

## c. Công cụ quản lý và xuất dữ liệu

Khi đơn nhiều lên, bạn sẽ cần 3 công cụ này:

**Bộ lọc chuyên sâu**

Tìm nhanh đơn hàng theo: **Vendor** (nhà cung cấp bán dịch vụ trên website của bạn), **Trạng thái**, **Khoảng ngày**, hoặc gõ **mã đơn, tên, email khách** vào ô tìm kiếm. Muốn lọc theo loại dịch vụ, hãy dùng hàng tab phía trên.

Tùy website, bạn có thể thấy thêm các ô lọc: **Nguồn đơn** (khách tự vào hay qua link CTV), **Kênh bán** (đặt từ khu đại lý hay trên web), **Cơ sở** và **Giữ chỗ đại lý**.

Vài cách lọc dùng được ngay:

- Lọc trạng thái **"Đang xử lý"**, rồi **"Chưa thanh toán"** → ra danh sách việc cần làm hôm nay.
- Lọc trạng thái **"Đang giữ chỗ"** → xem ai đang giữ chỗ mà chưa trả tiền để gọi nhắc.
- Lọc theo **khoảng ngày** của tháng trước → phục vụ chốt sổ cuối tháng.
- Gõ **mã đơn, tên hoặc email khách** vào ô tìm kiếm → khi khách gọi tới hỏi về đơn của họ.

> **Lưu ý:** Nếu bạn chỉ gõ **toàn chữ số**, hệ thống hiểu đó là **số thứ tự của đơn**, không phải số điện thoại. Vì vậy, gõ số điện thoại thường không ra kết quả. Hãy hỏi khách mã đơn, tên hoặc email.

**Hành động hàng loạt**

Làm hàng loạt nghĩa là xử lý nhiều đơn cùng lúc thay vì sửa từng cái. Tích chọn các đơn cần xử lý, chọn trạng thái mới (hoặc **Xóa**) ở ô **"Thao tác..."**, rồi **nhấn nút "OK"**.

> **Cẩn thận:** Chọn hành động xong mà **quên nhấn "OK"** thì không có gì xảy ra cả. Đây là lỗi phổ biến nhất ở màn hình này.

> **Lưu ý:** Đơn vé máy bay và eSIM **đã thanh toán** không xóa được, để không mất dấu tiền của khách. Khi chuyển đơn sang **Đã hủy**, phần tiền khách trả bằng **ví** sẽ được hoàn lại vào ví.

**Xuất dữ liệu (Export)**

Nhấn nút **"Export"** (màu xanh lá) để tải danh sách đơn hàng **theo bộ lọc đang chọn** về máy tính dưới dạng file bảng tính, mở được bằng Excel. Dùng khi bạn cần làm báo cáo doanh thu, đối soát với đối tác, hoặc gửi số liệu cho kế toán.

> **Mẹo quan trọng:** Hãy **lọc trước rồi mới Export**. Nếu bạn bấm Export khi đang xem toàn bộ danh sách, file tải về sẽ chứa tất cả đơn từ trước tới nay và bạn phải ngồi lọc lại trong Excel. Lọc đúng tháng cần báo cáo rồi mới Export sẽ tiết kiệm cho bạn rất nhiều thời gian.

![](../.gitbook/assets/pg108-1.png)

## Lưu ý & xử lý sự cố

**Khách báo đã đặt nhưng bạn không thấy đơn:**

- Kiểm tra xem bạn có đang bật **bộ lọc** nào không (lọc theo trạng thái, theo ngày, theo loại dịch vụ). Bộ lọc còn sót lại từ lần xem trước là nguyên nhân phổ biến nhất. Hãy xóa hết bộ lọc để xem toàn bộ danh sách.
- Đơn khách **bỏ dở giữa chừng** không hiện trong danh sách mặc định. Nếu đơn đang giữ chỗ, hãy lọc trạng thái **"Đang giữ chỗ"**.
- Tải lại trang bằng **Ctrl + F5** (giữ phím Ctrl rồi bấm F5).
- Với vé máy bay: đơn dang dở chưa thanh toán sẽ **tự hủy** sau một khoảng thời gian đã cài đặt. Xem thêm ở bài [3.6. Vé máy bay BGT](ve-may-bay-bgt.md).

**Số tiền "Đã thanh toán" không khớp với ngân hàng:** với các đơn **Offline Payment**, hệ thống không tự cập nhật được. Bạn phải đối chiếu sao kê ngân hàng rồi cập nhật tay vào đơn. Nếu tiền đã về mà đơn không đổi, quản trị viên nên xem thêm mục [Tiền về bất thường](tien-ve-bat-thuong.md).

**Bấm Export nhưng không thấy file đâu:** file đã tải về máy rồi. Hãy mở thư mục **Downloads** (Tải xuống) trên máy tính của bạn, hoặc nhìn xuống **góc dưới bên trái** trình duyệt — file vừa tải thường hiện ở đó.

**Lỡ hủy nhầm một đơn:** hãy liên hệ khách ngay để xác nhận lại, và báo quản trị viên của đơn vị bạn. Đừng tự tạo đơn mới trùng lặp, vì sẽ làm sai lệch số liệu thống kê.

## Xem thêm

- [3.20. Yêu cầu huỷ đơn](yeu-cau-huy-don.md) — duyệt yêu cầu huỷ của đại lý.
- [3.21. Tiền về bất thường](tien-ve-bat-thuong.md) — khoản tiền chưa ghi được vào đơn.
- [3.2. Khách sạn](khach-san.md) — nơi khai báo phòng và giá tạo ra các đơn khách sạn.
- [3.3. Tour](tour.md) — nơi khai báo tour tạo ra các đơn tour.
- [3.6. Vé máy bay BGT](ve-may-bay-bgt.md) — nơi cấu hình bán vé máy bay.
- [4.13. Báo cáo](../khoi-he-thong/bao-cao.md) — thống kê chuyên sâu hơn về doanh thu.
