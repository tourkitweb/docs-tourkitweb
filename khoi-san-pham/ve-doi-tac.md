# 3.18. Vé đối tác

Mục **Vé đối tác** dùng để bán vé vào khu vui chơi, khu tham quan mà bạn **mua lại từ một nhà cung cấp**, hiện là **ezCloud**. Danh sách khu, loại vé, giá vốn và số vé còn lại đều lấy từ ezCloud. Mã vé cũng do ezCloud xuất rồi tự gửi về cho khách.

Tên trong menu có kèm tên đối tác, ví dụ **"Vé đối tác · ezCloud"**. Ngoài website, khách chỉ thấy chữ "Vé vui chơi".

> **Đường dẫn:** Menu bên trái > **Vé đối tác · ezCloud**

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Nếu không thấy mục này trong menu, hãy liên hệ đơn vị triển khai, hoặc nhờ quản trị viên cấp quyền cho tài khoản.

> **Đừng nhầm với "Vé nhập tay":** vé bạn **tự có**, tự nhập giá và số lượng thì nằm ở mục [3.5. Vé nhập tay](su-kien.md).

> 📷 *[Cần chụp màn hình: menu Vé đối tác đang mở và màn Tổng quan với năm thẻ chỉ số]*

## Trong mục này có gì?

| Mục con | Dùng khi nào |
| --- | --- |
| **Tổng quan** | Mở đầu ca: đơn kẹt, vé bán hôm nay, lãi, tiền còn nợ khách |
| **Đơn vé** | Tra đơn, xử lý đơn chưa có vé |
| **Yêu cầu của khách** | Xem yêu cầu khách gửi khi website chỉ nhận yêu cầu, không bán online |
| **Phiếu hoàn tiền** | Sổ các khoản còn nợ khách |
| **Khu vui chơi** | Bật hoặc tắt bán từng khu |
| **Cấu hình giá** | Đặt mức lời |
| **Đồng bộ danh mục** | Lấy khu, loại vé, giá mới từ ezCloud |
| **Cài đặt API** | Khai báo kết nối, công tắc ngừng bán, chính sách huỷ |
| **Nhật ký webhook** | Xem các tín hiệu ezCloud gửi về (ví dụ "vé đã xuất") |
| **Hoá đơn đầu vào** | Hoá đơn ezCloud xuất cho công ty bạn |
| **Đối soát công nợ** | Tính số tiền phải trả ezCloud trong kỳ |
| **Nhật ký API** | Bản ghi trao đổi với ezCloud, dùng khi tra lỗi |
| **Luồng chạy & xử lý sự cố** | Tài liệu có sẵn trong hệ thống, kèm cấu hình đang chạy |

## Một đơn vé đi như thế nào?

1. Khách chọn khu, **chọn ngày**, chọn loại vé.
2. Khách bấm đặt. Hệ thống **giữ chỗ thật** ở ezCloud, chưa tốn tiền. Khách bỏ ngang thì hệ thống tự trả chỗ.
3. Khách **thanh toán cho bạn**.
4. Hệ thống xác nhận với ezCloud. Từ lúc này bạn **nợ ezCloud giá vốn** và vé được xuất.
5. Mã vé hiện trên web và gửi vào email khách.

Ba điều cần nhớ để trả lời khách cho đúng:

* **Mỗi đơn chỉ gồm một khu và một ngày.** Đặt xong không đổi ngày được. Muốn hai khu thì đặt hai đơn.
* **Vé đã xuất thì gần như không huỷ được.** Đừng hứa với khách là huỷ được.
* **Vé có thể không về ngay** sau khi thanh toán. Hãy nói với khách là "đang xử lý".

## Bắt đầu bán lần đầu

### Bước 1: Khai báo kết nối

Phần này nên làm cùng đơn vị triển khai. Vào **Cài đặt API** và điền **Host API**, **APIKey**, **SecretKey** do ezCloud cấp.

Tiếp theo là phần **Webhook** — đường để ezCloud báo về "vé đã xuất". Đặt tên đăng nhập và mật khẩu (có nút **"Tạo mật khẩu ngẫu nhiên"**), rồi gửi chúng cùng **"Đường dẫn nhận tín hiệu"** cho ezCloud đăng ký.

> **Nếu bỏ trống mật khẩu webhook:** mọi tín hiệu của ezCloud đều bị từ chối, vé sẽ không tự về.

Nhấn **"Lưu cài đặt"**, rồi nhấn **"Kiểm tra ngay"** ở khung **Kiểm tra kết nối**. Việc kiểm tra không tạo đơn và không tốn tiền.

### Bước 2: Lấy danh mục về

Vào **Đồng bộ danh mục**, chọn **"Đồng bộ đầy đủ"** và nhấn **"Bắt đầu đồng bộ"**.

Sau này hệ thống tự đồng bộ đầy đủ mỗi đêm và cập nhật giá mỗi 6 giờ. Tuy vậy, khi ezCloud gọi điện báo có khu mới hoặc đổi giá, hãy vào đây bấm tay để cập nhật ngay.

### Bước 3: Đặt giá bán

Xem phần **Cấu hình giá** bên dưới. Nếu bỏ qua, vé được bán **đúng bằng giá vốn**, tức là bạn không có lời.

### Bước 4: Viết chính sách huỷ

Ở **Cài đặt API**, phần **"Chính sách huỷ / hoàn hiển thị cho khách"**, viết câu sẽ hiện cạnh nút đặt. Để trống thì hệ thống dùng câu "Vé đã thanh toán không hoàn, không đổi ngày sử dụng."

> 📷 *[Cần chụp màn hình: Cài đặt API vé đối tác — phần kết nối, webhook và chính sách huỷ; che khoá và mật khẩu]*

## Cấu hình giá

Giá bán được tính từ **giá vốn** cộng thêm một **mức markup** (phần lời, tính theo % hoặc số tiền). Ở khung **"Cách tính giá bán"** bạn chọn một trong hai:

* **Theo giá vốn + markup** — ví dụ vốn 100.000đ cộng 15% thành 115.000đ. Chỉnh riêng được cho từng loại hình, từng khu, từng loại vé.
* **Theo giá trần (giá công bố của khu)** — mọi vé bán đúng giá khu công bố. Các mức riêng tạm ngưng nhưng vẫn được giữ lại, đổi về cách trên là áp lại.

Nhớ nhấn **"Lưu cách tính giá"**.

**Mức hẹp hơn sẽ thắng:** loại vé > khu vui chơi > loại hình > toàn cục.

### Đặt giá riêng cho một khu hoặc một loại vé

1. Ở bảng **Giá theo khu**, tìm khu cần sửa và nhấn **"Đặt giá vé"**.
2. Ô **"② Mức chung của khu"** áp cho mọi loại vé của khu.
3. Cần giá riêng cho loại vé nào thì điền ở dòng loại vé đó.
4. Nhấn **"Lưu giá của khu này"**.

> **Phân biệt ô trống và số 0:** để **trống** là dùng mức rộng hơn. Gõ **0** là bán **đúng giá vốn**, không phải ngừng bán. Muốn ngừng bán hãy dùng màn **Khu vui chơi**. (Quy ước này **khác với mục eSIM**, nơi số 0 là không bán.)

Hệ thống giữ giúp bạn hai giới hạn: giá bán không thấp hơn giá vốn, và không cao hơn giá công bố của khu theo thoả thuận với ezCloud. Đừng tắt ô **"Không bán vượt giá niêm yết của khu vui chơi"** khi ezCloud chưa đồng ý bằng văn bản.

> **Thấy nhãn "đại lý mua là lỗ"?** Phần ưu đãi của một hạng đại lý đang lớn hơn phần lời của vé đó. Bấm vào nhãn để xem phép tính, rồi tăng markup hoặc giảm mức hưởng của hạng. Đây chỉ là cảnh báo, hệ thống không chặn bán.

> 📷 *[Cần chụp màn hình: Cấu hình giá vé đối tác — khung Cách tính giá bán và một khu đang mở "Đặt giá vé"]*

## Khu vui chơi: bật và tắt bán

Tích chọn khu, nhấn **"Bật bán các khu đã chọn"** hoặc **"Tắt bán các khu đã chọn"**. Khu bị tắt biến mất khỏi website ngay lập tức.

Cột **"Bán được?"** cho biết lý do một khu không bán: **đã tắt bán** (bạn tắt), **không có giá** (hôm nay ezCloud không trả giá) hoặc **hãng đã bỏ**.

## Việc hằng ngày: xử lý đơn vé

### Một đơn có ba trạng thái, đừng đọc nhầm

Trang chi tiết đơn hiện ba dòng riêng, mỗi dòng trả lời một câu hỏi:

1. **Tiền của mình** — khách đã trả tiền cho bạn chưa?
2. **Đơn phía nhà cung cấp** — ezCloud còn giữ chỗ không?
3. **Xuất vé phía nhà cung cấp** — đã có mã vé chưa?

Đơn phía ezCloud "đã xác nhận" **chưa có nghĩa là đã có vé**. Chỉ khi **Cờ xuất vé** hiện **"Đã xuất vé"** mới báo khách là vé sẵn sàng.

### Đơn chưa có vé thì làm gì?

| Bạn thấy | Làm gì |
| --- | --- |
| Chưa thanh toán, không có mã đơn phía nhà cung cấp | Giữ chỗ không thành công. Mời khách đặt lại |
| Đã thanh toán, **"Chờ xuất vé"**, mới vài phút | Đợi. Hệ thống tự thử lại mỗi 5 phút |
| Đã thanh toán, **"Chờ xuất vé"** đã lâu | Nhấn **"Tra lại ở nhà cung cấp"**. Nút này chỉ xem, không tốn tiền |
| Đơn đã xác nhận với ezCloud, tra lại vẫn chưa có vé | Liên hệ ezCloud kèm mã đơn của họ |
| **"Xuất vé thất bại"** | Đọc lý do. Còn cứu được thì nhấn **"Xuất lại"**, không thì hoàn tiền cho khách |

Đã giải quyết xong ngoài hệ thống thì nhấn **"Đã xử lý tay"** và ghi chú lại, để đơn rời danh sách cần xử lý.

> **Cẩn thận với nút "Xuất lại":** đơn chưa từng xác nhận mà bấm nút này là **mua vé thật**, không huỷ lại được. Hãy đọc kỹ hộp cảnh báo hiện ra, đừng bấm thử cho biết.

**Khách không nhận được vé qua email:** mở chi tiết đơn, nhấn **"Gửi lại email vé cho khách"**, hoặc tải vé PDF rồi gửi qua Zalo.

> 📷 *[Cần chụp màn hình: chi tiết đơn vé — khung Thao tác và khung Ba trục trạng thái; che thông tin khách và mã vé]*

## Phiếu hoàn tiền

Khi đơn đã thu tiền mà bị huỷ, hệ thống tự ghi một **phiếu hoàn**. Phiếu chỉ là một dòng sổ nhắc bạn đang nợ khách. **Hệ thống không tự chuyển tiền.**

1. Vào **Phiếu hoàn tiền**, xem thẻ **"Còn nợ khách"**.
2. **Chuyển tiền thật** cho khách qua ngân hàng hoặc cổng thanh toán.
3. Quay lại, ghi số phiếu chi hoặc mã giao dịch vào ô bên cạnh, rồi nhấn **"Đã hoàn tiền"**.

> **Cẩn thận:** **"Đã hoàn tiền"** không bỏ đánh dấu lại được. Chuyển tiền trước, bấm nút sau. Tài khoản không có quyền hoàn tiền sẽ chỉ xem được danh sách.

> 📷 *[Cần chụp màn hình: màn Phiếu hoàn tiền, thẻ Còn nợ khách; che thông tin khách]*

## Yêu cầu của khách: khi không bán online

Nếu bạn chưa muốn bán online, vào **Cài đặt API** và tích **"Chỉ nhận yêu cầu — không bán online"**. Khách vẫn xem được các khu nhưng chỉ gửi yêu cầu, không đặt và không thanh toán.

Yêu cầu hiện ở mục **Yêu cầu của khách**, đồng thời ở màn [3.4. Yêu cầu báo giá](yeu-cau-bao-gia.md). Gọi cho khách, rồi nhấn **"Xử lý"** để đổi trạng thái, ghi giá đã báo và ghi chú.

> **Trước khi bật:** hãy xử lý xong các đơn đang chờ chuyển khoản. Đơn chưa trả tiền sẽ không thanh toán được nữa.

## Đối soát công nợ với ezCloud

Cuối kỳ, vào **Đối soát công nợ**, chọn khoảng ngày (có sẵn **Tháng này**, **Tháng trước**, **30 ngày**) và nhấn **"Xem"**. Số cần nhìn là **"Tổng giá vốn phải trả ezCloud"**. Nhấn **"Tải Excel"** để gửi kế toán.

* Kỳ tính theo **ngày xác nhận với ezCloud**, không theo ngày khách đặt.
* Nếu hiện khung **"Cần xem trước khi chốt số với ezCloud"**, hãy xử lý hết các dòng trong đó trước khi thanh toán.

> **Hoá đơn đầu vào** là hoá đơn ezCloud xuất cho **công ty bạn**. Khách lẻ cần hoá đơn thì xem bài [4.10.6. Hoá đơn điện tử MISA](../khoi-he-thong/tich-hop/hoa-don-dien-tu-misa.md).

> 📷 *[Cần chụp màn hình: màn Đối soát công nợ — bộ lọc kỳ, tổng phải trả và nút Tải Excel]*

## Hiện chung vé nhập tay và vé đối tác

Nếu bạn có cả hai loại vé, ở **Cài đặt API** tích **"Gộp "Vé nhập tay" vào trang danh sách vé vui chơi"**. Khách sẽ thấy tất cả vé trên cùng một trang, tìm và lọc chung. Mặc định công tắc này tắt.

## Lưu ý & xử lý sự cố

**Không khu nào bán được:** xem **Tổng quan** có dòng cảnh báo không. Thường do công tắc **"NGỪNG BÁN vé vui chơi"** đang bật, đang ở chế độ chỉ nhận yêu cầu, hoặc chưa nhập khoá API.

**Mọi đơn đều không giữ được chỗ:** nhấn **"Kiểm tra ngay"** ở Cài đặt API. Nếu báo lỗi, hãy nhờ kỹ thuật kiểm tra khoá và đồng hồ máy chủ, vì đồng hồ lệch quá 5 phút là ezCloud từ chối.

**Đơn nào cũng kẹt ở "Chờ xuất vé":** tín hiệu của ezCloud có thể không tới được. Mở **Nhật ký webhook**, nếu trống trơn thì báo kỹ thuật.

**Sửa giá rồi mà giá ngoài web không đổi:** có thể một mức hẹp hơn đang thắng mức bạn vừa sửa, hoặc giá đã chạm giá công bố (nhãn **"chạm trần"**), hoặc đang bán theo giá trần.

**Vừa đổi khoá hoặc Host API:** phải chạy lại **"Đồng bộ đầy đủ"**, vì mã khu của môi trường thử không dùng được ở môi trường thật.

**Không gửi ảnh chụp Nhật ký API ra ngoài công ty**, vì trong đó có thông tin khách hàng.

## Xem thêm

* [3.5. Vé nhập tay](su-kien.md) — vé bạn tự nhập giá và số lượng.
* [3.8. Booking](booking.md) — danh sách đơn chung của mọi dịch vụ.
* [3.17. eSIM du lịch](esim.md) — dịch vụ giao mã tự động khác.
* [Tiền về bất thường](tien-ve-bat-thuong.md) — khi tiền khách chuyển không khớp đơn.
