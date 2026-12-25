# 3.22. Dịch vụ sân bay

Mục **Dịch vụ sân bay** giúp bạn bán thêm các tiện ích ở sân bay: **phòng chờ**, **lối ưu tiên** (đi nhanh qua cửa an ninh), **đón tiễn**, **dịch vụ thêm** và **combo**.

Bạn không phải tự tạo sản phẩm. Danh mục lấy từ đối tác **AIPCON** (Airport Connects). Khách trả tiền cho bạn, hệ thống mua dịch vụ ở AIPCON rồi gửi voucher cho khách.

> **Đường dẫn:** Menu bên trái > **Dịch vụ sân bay**

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Xem phần [Bật tính năng](#bat-tinh-nang) bên dưới.

> 📷 *[Cần chụp màn hình: menu Dịch vụ sân bay đang mở, thấy đủ các mục con]*

## Hiểu trước: có hai cách bán

Đây là điều quan trọng nhất của trang này, vì hai cách bán có quy trình khác hẳn nhau.

| | **Bán voucher** | **Bán theo yêu cầu** |
| --- | --- | --- |
| Loại dịch vụ | Phòng chờ, Dịch vụ thêm, Combo | Lối ưu tiên, Đón tiễn (theo cài đặt mặc định) |
| Khách làm gì | Chọn, trả tiền ngay | Gửi thông tin chuyến bay, **chưa trả tiền** |
| Bạn làm gì | Không phải làm gì nếu đơn trôi chảy | Hỏi AIPCON, báo giá chốt, chốt lịch |
| Khách nhận gì | Voucher có mã QR qua email | Phiếu xác nhận dịch vụ |

> **Vì sao phải hỏi trước?** Lối ưu tiên và đón tiễn cần có nhân viên đứng chờ đúng chuyến bay. Thu tiền trước rồi mới biết sân bay không phục vụ được thì bạn phải hoàn tiền cho khách.

## Trong mục này có gì?

* **Yêu cầu dịch vụ** — các yêu cầu lối ưu tiên, đón tiễn chờ bạn xử lý.
* **Đơn hàng** — các đơn đã tạo và tình trạng xuất voucher.
* **Phiếu hoàn** — những khoản bạn còn nợ khách.
* **Đối soát** — giá bán, giá vốn và lãi theo tháng.
* **Webhook · Nhật ký API** — lịch sử trao đổi với AIPCON, dùng khi cần tra lỗi.
* **Sản phẩm & giá** — bật bán và sửa giá từng sản phẩm.
* **Cấu hình giá** — đặt mức cộng, trừ giá cho cả nhóm sản phẩm.
* **Đồng bộ danh mục** — lấy danh sách sản phẩm mới nhất từ AIPCON.
* **Cài đặt kết nối** — khai báo tài khoản AIPCON.

> **Thiếu vài mục?** Người chỉ có quyền xem sẽ không thấy **Cấu hình giá**, **Đồng bộ danh mục** và **Cài đặt kết nối**. Hãy liên hệ quản trị viên nếu bạn cần dùng.

## Bật tính năng <a href="#bat-tinh-nang" id="bat-tinh-nang"></a>

1. Vào **Kho Ứng Dụng**, tìm ô **Dịch vụ sân bay**.
2. Nếu ô ghi **Chưa cài đặt**, nhấn **Cài đặt**.
3. Nếu ô ghi **Chưa kích hoạt**, website chưa được cấp quyền dùng. Hãy liên hệ đơn vị triển khai.
4. Tải lại trang, menu **Dịch vụ sân bay** sẽ hiện ra.

Tính năng này **có tính phí**, giá ghi ngay trên ô ứng dụng.

## Chuẩn bị lần đầu

Làm đúng thứ tự dưới đây. Bỏ một bước thì khách có thể trả tiền mà không nhận được voucher.

### Bước 1: Khai tài khoản AIPCON

Vào **Dịch vụ sân bay** > **Cài đặt kết nối**. AIPCON cấp cho mỗi website một tài khoản riêng, bạn dán vào các ô:

* **Môi trường** — chọn **Thử nghiệm** khi đang thử, **Thật (bán cho khách)** khi mở bán.
* **client-id**, **api-key**, **Public key của AIPCON** — do AIPCON gửi.
* **Secret ký webhook** — do AIPCON gửi. Bỏ trống thì hệ thống từ chối mọi tin AIPCON báo về, nên bạn không biết khách đã dùng voucher hay AIPCON đã huỷ đơn.
* **Loại tài khoản** — chọn **đúng loại AIPCON đã cấp**, xem bảng dưới.
* **Email nhận cảnh báo** — nơi nhận thư khi xuất voucher lỗi, bán lỗ hoặc AIPCON huỷ đơn. Để trống thì gửi về email quản trị.

| Loại tài khoản | Trả tiền cho AIPCON | Lưu ý |
| --- | --- | --- |
| Đại lý — trả trước bằng ví | Trừ ví ngay lúc mua | Ví hết tiền thì không xuất được voucher |
| Đại lý — trả sau trong hạn mức công nợ | Ghi nợ | Vượt hạn mức thì không xuất được voucher |
| Đối tác — công nợ theo lượt dùng | Tính theo lượt khách dùng | Không có giá niêm yết, **phải tự nhập giá từng sản phẩm**; không bán combo |

Nhấn **Lưu cài đặt**.

> **Cẩn thận:** ở môi trường **Thử nghiệm**, voucher phát ra là voucher thử. Khách trả tiền thật vẫn không dùng được ở quầy.

> 📷 *[Cần chụp màn hình: trang Cài đặt kết nối, che các ô khoá]*

### Bước 2: Tạo cặp khoá và gửi cho AIPCON

Ở cột bên phải, khung **Cặp khoá của site**, nhấn **Tạo cặp khoá**. AIPCON dùng khoá này để gửi voucher cho riêng website của bạn.

Sau đó gửi AIPCON ba thứ ghi ở khung **Gửi AIPCON**: **IP máy chủ**, **public key** và **URL webhook**.

> **Đừng nhấn "Tạo lại cặp khoá" khi đang bán.** Tạo lại thì phải gửi khoá mới cho AIPCON, trong lúc chờ sẽ không đọc được voucher.

### Bước 3: Kiểm tra kết nối

Nhấn nút **Kiểm tra kết nối**. Nếu báo lỗi, màn hình có ghi gợi ý nguyên nhân. Đừng bấm liên tục vì mỗi lần bấm đều tính vào hạn mức gọi của tài khoản.

### Bước 4: Lấy danh mục

Vào **Đồng bộ danh mục** > nhấn **Bắt đầu** và chờ chạy xong. Từ sau lần này, hệ thống tự cập nhật mỗi đêm. Bạn chỉ cần bấm tay khi AIPCON báo có sản phẩm mới.

### Bước 5: Đặt giá và bật bán

Sản phẩm mới về **luôn ở trạng thái chưa bán**, để bạn kịp xem giá trước. Làm tiếp hai phần dưới đây.

## Cấu hình giá

Vào **Cấu hình giá** để đặt mức chung, đỡ phải sửa từng sản phẩm.

**Cách tính:** giá bán = giá niêm yết của AIPCON cộng hoặc trừ mức bạn đặt, rồi làm tròn lên 1.000đ.

* Chọn kiểu **%** hoặc **đ**, rồi nhập **Mức**.
* **Ô trống** = không đặt mức ở dòng đó. **Số 0** = bán đúng giá niêm yết. **Số âm** = bán thấp hơn giá niêm yết.
* Tích **Tạm tắt** để ngưng một mức mà không phải xoá số.

Khi nhiều mức cùng áp vào một sản phẩm, mức **hẹp nhất** được dùng: sản phẩm, rồi sân bay, rồi loại dịch vụ, rồi toàn bộ sản phẩm.

Ví dụ: toàn bộ sản phẩm đặt 10%, riêng một sân bay đặt 5%. Sản phẩm ở sân bay đó được cộng 5%, không phải 15%.

Nhấn **Lưu cấu hình giá**.

> **Giá niêm yết không phải giá vốn.** Đó là giá AIPCON bán cho khách lẻ. Giá vốn thật chỉ biết sau khi mua, xem ở mục **Đối soát**.

## Sản phẩm & giá

### Bật bán nhiều sản phẩm một lúc

1. Vào **Sản phẩm & giá**, lọc theo sân bay, loại hoặc trạng thái.
2. Tích các sản phẩm cần bán.
3. Ở ô phía dưới, chọn **Bật bán** rồi nhấn **Áp dụng**.
4. Nhìn cột **Bán được?**. Nếu ghi **Không**, ngay bên dưới có lý do.

### Sửa một sản phẩm

Nhấn vào tên sản phẩm:

* **Bật bán sản phẩm này** — tích để bán.
* **Voucher ghi tên khách?** — chọn **Có** thì khách phải nhập tên từng người.
* **Giá theo kỳ hạn** — kỳ hạn là số tháng voucher còn dùng được. Nhập giá tay ở đây thì giá này **thắng mọi mức** cộng trừ. Để trống thì tính theo mức chung.
* **Mức riêng của sản phẩm** — mức cộng trừ chỉ dành cho sản phẩm này.

Nhấn **Lưu**.

> 📷 *[Cần chụp màn hình: trang Sản phẩm & giá, có một dòng "Đang bán" và một dòng "Không" kèm lý do]*

## Đưa trang lên website

Ở **Cài đặt kết nối**, khung **Khác** có đường dẫn trang khách. Sao chép đường dẫn đó, rồi thêm vào menu website theo bài [4.6. Menu](../khoi-he-thong/menu.md).

Cũng tại trang này, bạn đổi được **Ảnh nền đầu trang khách** và **Logo của site trên vé**.

## Xử lý yêu cầu dịch vụ

Phần này dành cho **lối ưu tiên** và **đón tiễn**. Vào **Yêu cầu dịch vụ**, bắt đầu từ tab **Cần xử lý**.

### Bước 1: Hỏi AIPCON

Nhấn **Mở** ở yêu cầu cần xử lý. Ở khung **Nội dung gửi Airport Connects**, nhấn **Chép nội dung** rồi gửi cho AIPCON. Hệ thống **không tự gửi**, bạn phải làm bước này.

### Bước 2: Trả lời khách

**Nếu phục vụ được**, điền khung **Phục vụ được**:

* **Tổng tiền người gửi trả (VND)** — số cuối cùng khách trả, gồm cả phụ phí. Số này không bị trừ thêm chiết khấu đại lý.
* **Thanh toán trước** — hạn trả tiền. Quá hạn thì yêu cầu hết hiệu lực.
* **Điểm hẹn**, **Người đón / số liên hệ tại sân bay**, **Lời nhắn** — bổ sung sau cũng được.

Nhấn **Xác nhận phục vụ được**. Khách nhận tin báo để thanh toán.

**Nếu không phục vụ được**, nhập **Lý do** rồi nhấn **Báo không phục vụ được**. Khách đã trả tiền thì hệ thống ghi phiếu hoàn, bạn tự chuyển khoản lại.

### Bước 3: Chốt lịch sau khi khách trả tiền

Yêu cầu chuyển sang **Đã thanh toán — chờ chốt lịch**. Bạn chốt với AIPCON, điền **Điểm hẹn** (bắt buộc), **Mã xác nhận của AIPCON** và **Tiền trả AIPCON**. Sau đó nhấn **Đã chốt lịch — gửi phiếu xác nhận**.

> **Đừng quên bước này.** Khách đã trả tiền nhưng chưa có phiếu, chưa biết gặp ai, ở đâu.

### Khách đổi chuyến bay

Khi khách **chưa trả tiền**, mở khung **Đổi chuyến bay / thông tin khách**, sửa rồi nhấn **Lưu thay đổi & chờ xác nhận lại**. Giá chốt cũ bị bỏ, bạn hỏi lại AIPCON và báo giá mới.

### Các trạng thái

| Trạng thái | Nghĩa là gì |
| --- | --- |
| Chờ xác nhận | Đến lượt bạn hỏi AIPCON và trả lời |
| Phục vụ được — chờ thanh toán | Chờ khách trả tiền |
| Chờ xác nhận tiền | Khách chọn chuyển khoản hoặc trả tại văn phòng, bạn kiểm tra tiền về |
| Hết hạn | Khách không trả đúng hạn. Vẫn xác nhận lại được nếu chưa tới giờ bay |
| Đã thanh toán — chờ chốt lịch | Đến lượt bạn chốt với AIPCON |
| Đã chốt lịch | Xong, khách đã có phiếu |
| Không phục vụ được | Đã từ chối |

> 📷 *[Cần chụp màn hình: chi tiết một yêu cầu dịch vụ, thấy khung "Nội dung gửi Airport Connects" và khung "Phục vụ được"]*

## Theo dõi đơn hàng

Vào **Đơn hàng**. Đơn trôi chảy thì bạn không phải làm gì. Hãy lọc **Cần người xử lý** để thấy đơn đang vướng.

Các trạng thái ở cột **Xuất voucher**: **Chờ xuất**, **Đang xuất**, **Đã xuất**, **Hỏng — cần xử lý**.

Nhấn vào mã đơn để thao tác:

* **Tải vé (PDF)** — tải file voucher để gửi khách qua Zalo khi họ không tìm thấy email.
* **Gửi lại thư voucher** — gửi lại email cho khách.
* **Xuất lại** — thử mua lại voucher sau khi đã sửa nguyên nhân, ví dụ đã nạp thêm tiền vào ví AIPCON.
* **Đã xử lý tay** — đánh dấu bạn đã tự giải quyết ngoài hệ thống.
* **Ghi phiếu hoàn** — ghi nhận còn nợ tiền khách.

## Phiếu hoàn

Voucher đã mua **không huỷ, không hoàn tiền**, và khách được báo điều này trước khi trả tiền. Phiếu hoàn chỉ dành cho trường hợp bạn không giao được dịch vụ, hoặc AIPCON huỷ đơn.

1. Vào **Phiếu hoàn** > tab **Còn nợ khách**.
2. **Chuyển khoản cho khách trước.** Hệ thống không tự chuyển đồng nào.
3. Nhập **Mã giao dịch**, rồi nhấn **Đã hoàn**.

Tab **AIPCON đã huỷ — chờ quyết** là những đơn bạn cần mở ra và tự quyết định có hoàn cho khách hay không.

## Đối soát

Chọn tháng rồi nhấn **Xem** để thấy số đơn, giá bán, giá vốn và lãi. Nhấn **Tải Excel** để gửi kế toán. Đơn chưa có giá vốn không được tính vào lãi.

Với tài khoản **Đối tác**, AIPCON không báo giá vốn từng đơn. Bạn đối chiếu cột **Lượt check-in** với bảng kê AIPCON gửi hằng tháng.

## Lưu ý & xử lý sự cố

**Khách trả tiền rồi mà chưa có voucher.** Hệ thống tự thử lại 5 phút một lần. Nếu đơn chuyển sang **Hỏng — cần xử lý**, mở đơn đọc dòng **Lý do (người trực)**, sửa nguyên nhân rồi nhấn **Xuất lại**.

**Báo ví AIPCON không đủ tiền.** Nạp thêm vào ví AIPCON, rồi mở đơn nhấn **Xuất lại**.

**Không thấy nút "Xuất lại".** Đơn đang có phiếu hoàn chờ, tức khách sắp được trả tiền. Muốn xuất lại thì phải huỷ phiếu hoàn trước và ghi rõ lý do.

**Đơn báo "xung đột mã tham chiếu".** Đừng tự mua lại. Gửi mã tham chiếu trong đơn cho AIPCON đối chiếu, xử lý xong thì nhấn **Đã xử lý tay**.

**Sản phẩm đã bật mà khách không thấy.** Xem lý do ở cột **Bán được?**. Hay gặp nhất là chưa có giá, hoặc không còn kỳ hạn nào đang bán.

**Tài khoản Đối tác đặt mức cộng giá mà không có tác dụng.** Loại này không có giá niêm yết để cộng. Bạn phải nhập giá tay từng sản phẩm.

**Kiểm tra kết nối báo đồng hồ lệch.** Nhờ kỹ thuật chỉnh giờ máy chủ. Lệch quá 5 phút là hệ thống từ chối tin AIPCON gửi về.

## Xem thêm

* [3.6. Vé máy bay BGT](ve-may-bay-bgt.md)
* [3.23. Xe đưa đón](xe-dua-don.md)
* [3.8. Booking](booking.md) — danh sách đơn chung của mọi dịch vụ
* [Tiền về bất thường](tien-ve-bat-thuong.md) — đơn đã trả tiền nhưng chưa giao được
* [Hướng dẫn cài đặt](../khoi-he-thong/huong-dan-cai-dat.md) — kiểm tra xem còn thiếu bước nào
* [4.14. Kho ứng dụng](../khoi-he-thong/kho-ung-dung.md)
