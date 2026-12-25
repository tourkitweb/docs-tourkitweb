# 1.7. Cơ sở đại lý

Nếu bạn có nhiều văn phòng hoặc chi nhánh cùng phục vụ đại lý, sớm muộn bạn sẽ hỏi: **đơn này thuộc doanh thu của chi nhánh nào?** Hỏi từng đại lý thì mất công và dễ cãi nhau.

Tính năng **Cơ sở đại lý** trả lời câu hỏi đó một cách tự động. Mỗi cơ sở có một địa chỉ web riêng, ví dụ `hanoi.doitac.tencongty.vn` và `saigon.doitac.tencongty.vn`. Đại lý đặt đơn ở địa chỉ nào thì doanh thu tính cho cơ sở đó.

> **Đường dẫn:** Menu bên trái > **Quản lý Đại lý** > **Cơ sở đại lý**
>
> Màn thống kê nằm ngay bên dưới: **Thống kê theo cơ sở**.

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Hai mục trên chỉ hiện khi website đã có **tên miền dành cho đối tác**. Nếu không thấy, hãy liên hệ đơn vị triển khai.

> 📷 _\[Cần chụp màn hình: màn Cơ sở đại lý có 2–3 cơ sở, thấy khung trạng thái "Đang chạy" và nút Thêm cơ sở]_

***

## Bốn quy tắc cần hiểu trước

* **Tính theo nơi đặt đơn, không theo người đặt.** Cùng một đại lý, hôm nay đặt ở Hà Nội thì tính cho Hà Nội, mai đặt ở Sài Gòn thì tính cho Sài Gòn.
* **Tính lúc tạo đơn.** Đơn giữ chỗ ở cơ sở A rồi thanh toán ở cơ sở B vẫn thuộc về A.
* **Mọi đại lý vào được mọi cơ sở.** Bạn không phải phân đại lý vào cơ sở nào.
* **Đơn cũ không được tính lại.** Đơn đặt trước khi bật tính năng không thuộc cơ sở nào.

***

## Phần 1: Chuẩn bị và bật tính năng

Hãy làm **đúng thứ tự** dưới đây. Bật trước khi có cơ sở thì đại lý vào mà không có nơi nào để chọn.

**Bước 1 — Nhờ đơn vị triển khai chuẩn bị địa chỉ web.** Các địa chỉ con phải được trỏ về website và có ổ khóa bảo mật. Việc này chỉ làm một lần.

**Bước 2 — Tạo các cơ sở** (xem Phần 2).

**Bước 3 — Bật tính năng.** Vào **Cài đặt > Chung & giao diện > Trang đối tác**, tìm khối **"Đại lý theo cơ sở"**, tích ô **Bật đại lý theo cơ sở**.

**Bước 4 — Chọn địa chỉ gốc dùng làm gì.** Địa chỉ gốc là địa chỉ không có tên cơ sở phía trước, ví dụ `doitac.tencongty.vn`:

| Lựa chọn | Đại lý mở địa chỉ gốc sẽ thấy | Hợp với |
| --- | --- | --- |
| **Trang chọn cơ sở** | Danh sách cơ sở để bấm vào | Các cơ sở ngang hàng nhau |
| **Trang giới thiệu** | Trang quảng bá chương trình đại lý | Đang cần tuyển thêm đại lý |
| **Trụ sở chính** | Làm việc luôn như một cơ sở | Có một văn phòng chính và vài chi nhánh |

Chọn **Trụ sở chính** thì nhớ chọn thêm **Cơ sở làm trụ sở chính**.

**Bước 5 — Lưu, rồi quay lại màn Cơ sở đại lý.** Khung trên cùng phải báo **"Đang chạy"**. Nếu còn báo tắt, khung đó có sẵn nút **Bật ngay** hoặc nút mở đúng trang cài đặt cần sửa.

> 📷 _\[Cần chụp màn hình: Cài đặt > Chung & giao diện > Trang đối tác, khối "Đại lý theo cơ sở"]_

***

## Phần 2: Thêm và sửa cơ sở

Nhấn **Thêm cơ sở** rồi điền:

* **Tên cơ sở** (bắt buộc) — Tên đại lý nhìn thấy, ví dụ "Chi nhánh Hà Nội".
* **Tên miền con** (bắt buộc) — Phần đứng trước địa chỉ gốc, ví dụ `hanoi`. Chỉ dùng chữ thường không dấu, số và dấu gạch ngang, dài 3–30 ký tự, không bắt đầu hoặc kết thúc bằng gạch ngang, không trùng cơ sở khác.
* **Trạng thái** — **Đang mở** hoặc **Đã khoá**.
* **Hotline cơ sở**, **Logo cơ sở**, **Favicon cơ sở** — Để đại lý nhận ra mình đang ở đúng cơ sở. Favicon là hình nhỏ trên thẻ trình duyệt.
* **Thứ tự** — Số nhỏ hiện trước.

Nhấn **Lưu cơ sở**, sau đó mở thử địa chỉ mới trên trình duyệt để chắc chắn nó chạy.

> 📷 _\[Cần chụp màn hình: form thêm cơ sở, đã điền tên và tên miền con]_

**Các nút trên từng cơ sở:**

* **Thống kê** — Xem doanh thu của riêng cơ sở này.
* **Sửa** — Đổi thông tin.
* **Khoá / Mở lại** — Khi khoá, ai mở địa chỉ của cơ sở sẽ được đưa về trang chọn cơ sở. Đơn cũ vẫn còn trong thống kê.
* **Xoá** — Chỉ xoá được cơ sở **chưa có đơn nào**. Cơ sở đã có đơn thì hãy khoá.

> **Cẩn thận khi đổi tên miền con:** địa chỉ cũ ngừng chạy ngay. Đại lý đã lưu địa chỉ cũ sẽ không vào được, nên hãy báo cho họ trước.

***

## Phần 3: Đại lý nhìn thấy gì?

* Trong khu đại lý có dải chữ **"Đang làm việc tại …"**, nhắc rằng đơn đặt ở đây tính doanh thu cho cơ sở này.
* Nút **Chuyển cơ sở** để sang cơ sở khác. Mỗi cơ sở là một địa chỉ riêng nên đại lý phải **đăng nhập lại**, vẫn bằng tài khoản cũ.
* Trang **"Chọn cơ sở làm việc"** liệt kê các cơ sở đang mở, bấm **Vào cơ sở** để bắt đầu.

> **Nên dặn đại lý:** nhìn dải "Đang làm việc tại …" trước khi đặt đơn. Đặt nhầm cơ sở thì doanh thu cũng tính nhầm.

> 📷 _\[Cần chụp màn hình: khu đại lý ở một cơ sở, thấy dải "Đang làm việc tại …" và nút Chuyển cơ sở]_

***

## Phần 4: Thống kê theo cơ sở

1. Vào **Quản lý Đại lý > Thống kê theo cơ sở**.
2. Chọn **Từ ngày đặt**, **Đến ngày**, **Dịch vụ** rồi nhấn **Xem**.
3. Bấm vào tên một cơ sở để xem ai đặt nhiều nhất và danh sách đơn trong kỳ.
4. Nhấn **Xuất Excel** nếu cần gửi cho kế toán.

| Cột | Nghĩa là |
| --- | --- |
| **Doanh thu** | Tiền của các đơn đã thanh toán, xác nhận hoặc hoàn thành |
| **Đơn đã TT** | Số đơn đã thanh toán |
| **Tổng đơn** | Mọi đơn trong kỳ |
| **Chờ TT**, **Tiền chờ TT** | Số đơn chưa trả tiền và số tiền của chúng |
| **Huỷ** | Số đơn đã huỷ |

> **Kỳ tính theo ngày đặt đơn.** Đơn đặt cuối tháng 5, thanh toán đầu tháng 6 vẫn nằm trong tháng 5. Hãy thống nhất điều này với kế toán trước khi đối chiếu.

> 📷 _\[Cần chụp màn hình: màn Thống kê theo cơ sở, thấy bảng so sánh các cơ sở]_

***

## Lưu ý & xử lý sự cố

**Địa chỉ của cơ sở mới không mở được, hoặc báo không an toàn.** Địa chỉ con chưa được trỏ về website hoặc chưa có ổ khóa bảo mật. Gửi đúng địa chỉ đó cho đơn vị triển khai.

**Mở địa chỉ cơ sở nhưng bị đưa về trang chọn cơ sở.** Cơ sở đang **Đã khoá**. Vào danh sách, nhấn **Mở lại**.

**Màn hình báo "Đại lý theo cơ sở" đang TẮT.** Nhấn **Bật ngay** trong khung đó.

**Màn hình báo "Dùng tên miền đối tác" đang tắt.** Bật tên miền đối tác trước, tại **Cài đặt > Chung & giao diện > Trang đối tác**. Cơ sở không chạy được nếu thiếu nó.

**Không lưu được, báo tên miền con không hợp lệ.** Kiểm tra dấu tiếng Việt, chữ hoa và khoảng trắng. Một số tên được hệ thống dành riêng, gặp trường hợp đó hãy chọn tên khác.

**Doanh thu các cơ sở cộng lại ít hơn báo cáo đại lý.** Đơn đặt trước khi bật tính năng không thuộc cơ sở nào, nên không nằm trong bảng này.

**Đại lý báo phải đăng nhập lại khi chuyển cơ sở.** Đúng như thiết kế: mỗi địa chỉ đăng nhập riêng.

**Đồng nghiệp là Sales không thấy hai mục này.** Sales chỉ được xem đại lý mình phụ trách, nên không vào được số liệu chung của các cơ sở.

## Xem thêm

* [1.2. Quản lý đại lý](quan-ly-dai-ly.md) — danh sách, hạng, ví và báo cáo theo từng đại lý.
* [Chương trình đại lý](../chuong-trinh-dai-ly.md) — trang hướng dẫn dành cho đại lý.
* [4.9. Cài đặt](../khoi-he-thong/cai-dat.md) — nơi bật tên miền đối tác.
