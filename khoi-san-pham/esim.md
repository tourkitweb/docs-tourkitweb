# 3.17. eSIM du lịch

**eSIM** là chiếc SIM không có nhựa: khách quét một mã QR là điện thoại tự cài, ra nước ngoài có mạng ngay. Mục **eSIM du lịch** cho website của bạn bán loại SIM này và **tự giao mã QR** cho khách sau khi thanh toán.

Bạn không tự làm ra eSIM mà mua lại của nhà cung cấp **Bluesim**. Hiểu được hai túi tiền dưới đây là hiểu gần hết mục này:

* **Túi 1 — tiền khách trả bạn:** vào tài khoản hoặc cổng thanh toán của công ty bạn.
* **Túi 2 — ví trả trước ở Bluesim:** công ty bạn nạp sẵn. Mỗi eSIM bán ra bị trừ một khoản giá vốn trong ví này.

> **Quan trọng nhất cả trang:** tiền khách trả **không tự chảy sang ví Bluesim**. Kế toán phải nạp ví định kỳ. Ví cạn nghĩa là khách đã trả tiền mà bạn chưa có hàng để giao.

> **Đường dẫn:** Menu bên trái > **eSIM du lịch**

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Nếu không thấy mục này trong menu, hãy liên hệ đơn vị triển khai, hoặc nhờ quản trị viên cấp quyền cho tài khoản.

> 📷 *[Cần chụp màn hình: menu eSIM du lịch đang mở và màn Tổng quan — dòng số dư ví, bốn thẻ chỉ số]*

## Trong mục này có gì?

| Mục con | Dùng khi nào |
| --- | --- |
| **Tổng quan** | Mở đầu ngày: ví còn bao nhiêu, có đơn nào kẹt, còn nợ khách nào không |
| **Đơn eSIM** | Tra một đơn, xử lý đơn kẹt |
| **SIM đã bán** | Tra từng chiếc eSIM, xem dung lượng còn lại, huỷ và hoàn |
| **Kho gói** | Xem gói nào đang bán, bật hoặc tắt từng gói |
| **Cấu hình giá** | Đặt mức lời |
| **Đồng bộ danh mục** | Lấy danh sách gói mới nhất từ Bluesim |
| **Cài đặt API** | Khai báo kết nối, các chốt an toàn, công tắc ngừng bán |
| **API Logs** | Nhật ký trao đổi với Bluesim, dùng khi tra lỗi |
| **Luồng chạy & xử lý sự cố** | Tài liệu có sẵn trong hệ thống, kèm cấu hình đang chạy |
| **Kịch bản kiểm thử** | Danh sách việc cần thử khi mới cài đặt; dùng hằng ngày thì không cần mở |

## Một đơn eSIM đi như thế nào?

1. Khách chọn nước, chọn gói và bấm mua. Hệ thống tạo **đơn nháp**, chưa ai mất đồng nào.
2. Khách **thanh toán cho bạn**.
3. Hệ thống mua eSIM của Bluesim, **trừ ví trả trước**, rồi lấy mã QR về.
4. Mã QR hiện ngay trên web và được gửi vào **email** của khách.

> **Vì sao thu tiền trước, mua sau?** Nếu mua trước, mỗi khách đổi ý là bạn ôm một chiếc eSIM đã trả tiền mà rất khó bán lại.

## Bắt đầu bán lần đầu

Làm đúng thứ tự dưới đây. Bỏ qua bước nào thì gói sẽ không bán được.

### Bước 1: Khai báo kết nối

Vào **Cài đặt API**, phần **Kết nối Bluesim**, điền ba ô theo thông tin Bluesim gửi cho bạn:

* **Host API** — địa chỉ máy chủ của Bluesim.
* **Đường dẫn API** — chọn bản gốc (Peacom) hay bản V1 (Bluecom), đúng với khoá bạn được cấp.
* **Khoá API** — giống như chìa khoá. Vì an toàn, màn hình không bao giờ in lại đầy đủ khoá này.

Nhấn **"Lưu cài đặt"**, sau đó nhấn **"Kiểm tra kết nối"**. Việc kiểm tra không tạo đơn và không tốn tiền.

> **Cẩn thận:** ba ô này là **một bộ**. Đổi một ô mà quên hai ô kia thì mọi trao đổi với Bluesim đều hỏng. Đổi sang bộ khác thì danh sách gói cũng khác, nên phải đồng bộ lại.

### Bước 2: Lấy danh sách gói về

Vào **Đồng bộ danh mục** > nhấn **"Bắt đầu đồng bộ"** và chờ chạy xong. Việc này chỉ đọc danh sách, không mua gì, nên chạy bao nhiêu lần cũng được.

Lỡ dừng giữa chừng thì nút đổi thành **"Tiếp tục từ trang…"**, bấm là chạy tiếp đúng chỗ. Từ đó về sau hệ thống tự đồng bộ mỗi đêm.

### Bước 3: Đặt mức lời

Vào **Cấu hình giá** và đặt ít nhất **"1. Mức mặc định"**. Khi chưa có mức nào, mọi gói đều hiện **"chưa bán"**. Đây là chốt an toàn để bạn không bán đúng bằng giá vốn. Xem chi tiết ở phần dưới.

### Bước 4: Điền email nhận cảnh báo

Quay lại **Cài đặt API**, phần **Chốt an toàn**:

* **Email nhận cảnh báo** — nơi nhận thư khi có đơn kẹt. Bỏ trống thì dùng email quản trị chung. Hãy điền email có người đọc hằng ngày.
* **Cảnh báo khi số dư ví dưới (đ)** — số dư xuống dưới mức này thì hệ thống gửi thư nhắc nạp, tối đa một thư mỗi 6 giờ. Để `0` là không báo.

### Bước 5: Mua thử

Tự đặt một gói rẻ nhất như khách thật để chắc chắn mã QR về tới email.

> **Lưu ý:** mua thử là **mua thật**, ví Bluesim bị trừ tiền.

> 📷 *[Cần chụp màn hình: màn Cài đặt API eSIM — phần Kết nối Bluesim và Chốt an toàn, che khoá API]*

## Cấu hình giá

Có hai cách tính, chọn ở khung **"Cách tính giá bán"**:

* **Giá vốn + mức lợi nhuận (mặc định)** — bạn tự quyết định cộng thêm bao nhiêu.
* **Theo giá bán lẻ đề xuất của nhà cung cấp** — bán đúng giá Bluesim đề xuất. Gói nào không có giá đề xuất, hoặc giá đề xuất không cao hơn giá vốn, vẫn tính theo cách thứ nhất.

Mức lợi nhuận đặt được ở ba bảng, theo **% trên giá vốn** hoặc **cộng số tiền**:

1. **Mức mặc định** — áp cho mọi gói.
2. **Theo nguồn hàng**.
3. **Theo quốc gia** — chỉ áp cho gói riêng của từng nước. Gói dùng cho nhiều nước lấy mức nguồn hàng hoặc mức mặc định.

**Mức cụ thể hơn sẽ thắng:** quốc gia thắng nguồn hàng, nguồn hàng thắng mặc định.

| Giá vốn | Mức đặt | Giá bán |
| --- | --- | --- |
| 100.000đ | 50% | 150.000đ |
| 25.000đ | 50% | 37.500đ, làm tròn lên thành **38.000đ** |

> **Phân biệt ô trống và số 0:** để **trống** là dùng mức chung bên trên. Gõ **0** là **không bán** gói thuộc phạm vi đó. Hai cái khác nhau hoàn toàn.

Nhấn **"Lưu cấu hình giá"**, giá ngoài website đổi ngay. Khung **"Xem thử"** hiển thị theo cấu hình **đã lưu**, không theo số bạn đang gõ dở.

> 📷 *[Cần chụp màn hình: màn Cấu hình giá eSIM — khung Cách tính giá bán, Mức mặc định và khung Xem thử]*

## Kho gói

Bảng này liệt kê mọi gói kèm nơi dùng, dung lượng, hạn, giá vốn, giá bán. Muốn ngừng bán vài gói: tích chọn gói > chọn **"Tắt, không bán"** > nhấn **"Áp dụng cho mục đã chọn"**. Muốn bán lại thì chọn **"Bật bán"**.

Trạng thái **"Hãng đã bỏ"** nghĩa là Bluesim không còn bán gói đó. Hệ thống tự ẩn khỏi website, bạn không cần làm gì.

## Việc hằng ngày: xử lý đơn

Mở **Tổng quan** đầu mỗi ngày và nhìn bốn thẻ: **Đơn đã thu tiền, chờ giao** · **Đơn cần người xử lý** · **eSIM đã giao cho khách** · **Còn nợ khách (đã huỷ, chưa hoàn)**. Bấm vào thẻ nào thì mở danh sách tương ứng.

### Đọc trạng thái giao hàng

| Trạng thái | Nghĩa là | Bạn làm gì |
| --- | --- | --- |
| **Chờ giao** | Đã thu tiền, chưa giao xong. Hệ thống tự thử lại mỗi 5 phút | Thường không cần làm gì |
| **Đang giao** | Hệ thống đang lấy eSIM | Đợi vài giây rồi tải lại trang |
| **Đã giao đủ** | Khách đã có đủ mã QR | Không cần làm gì |
| **Giao thiếu** | Khách mua nhiều chiếc nhưng hãng chỉ giao được một phần | Cần bạn xử lý |
| **Chưa giao được** | Hệ thống đã dừng hẳn | Cần bạn xử lý |

> **Vì sao hai trạng thái cuối không tự chạy lại?** Vì hệ thống không chắc Bluesim đã trừ tiền hay chưa. Tự mua lại có thể thành mua hai lần. Lúc này cần một người quyết định.

### Xử lý đơn kẹt

**Bước 1:** Vào **Đơn eSIM**, lọc **"Cần người xử lý"**, nhấn **"Chi tiết"** và đọc **lý do** trên đầu trang.

**Bước 2:** Xử lý theo lý do:

| Lý do | Cách xử lý |
| --- | --- |
| Ví Bluesim không đủ số dư | Báo kế toán nạp ví. Đơn còn ở **Chờ giao** thì hệ thống tự giao trong khoảng 5 phút |
| Nhà cung cấp đã tăng giá | Chấp nhận giá mới thì nâng **"Ngưỡng bỏ qua lệch giá vốn (%)"** ở Cài đặt API rồi nhấn **"Giao lại"**. Không thì hoàn tiền cho khách |
| Hãng ngừng bán gói (PACKAGE NOT FOUND) | Hoàn tiền, hoặc mời khách mua gói tương đương |
| Đã mua thành công nhưng chưa nhận được mã eSIM | Gửi Bluesim mã yêu cầu ghi trong lý do để xin lại số serial, dán vào ô **"Nhập serial Bluesim gửi lại"** rồi nhấn **"Ghi serial và giao"**. Hệ thống không mua thêm |

**Bước 3:** Nếu bạn đã giải quyết xong **ngoài hệ thống** (ví dụ đã hoàn tiền), nhấn **"Đã xử lý tay"** để đơn rời danh sách cần xử lý. Bấm nhầm thì có nút **"Bỏ đánh dấu"**.

> **Nút "Giao lại" có mua trùng không?** Những chiếc đã mua hoặc đã giao xong sẽ không bị mua lại. Nhưng với đơn **chưa mua được chiếc nào**, bấm nút này là mua thật và trừ ví.

> 📷 *[Cần chụp màn hình: chi tiết một đơn eSIM cần xử lý — dòng lý do, nút Giao lại, nút Đã xử lý tay; che thông tin khách]*

### Khách mất email chứa mã QR

Mã QR vẫn nằm trong đơn. Vào menu **Quản lý đơn hàng** (xem bài [3.8. Booking](booking.md)), tìm đơn eSIM đó, mở danh sách thao tác của đơn và chọn **"Gửi lại email eSIM"**. Email chỉ gửi tới địa chỉ ghi trên đơn.

## SIM đã bán: xem dung lượng, huỷ và hoàn

Tìm theo serial, ICCID, mã đơn, email hoặc số điện thoại. Mỗi dòng là **một chiếc eSIM**. Nút hình mũi tên xoay ở cột **Thao tác** dùng để hỏi nhà mạng dung lượng còn lại.

### Khách muốn huỷ

Kiểm tra trước khi hứa với khách, vì không phải chiếc nào cũng huỷ được:

* **eSIM bản gốc (Peacom):** một số gói huỷ được khi khách **chưa cài** vào máy.
* **eSIM bản V1 (Bluecom):** đã giao mã QR là **không huỷ qua hệ thống được**. Nút **"Huỷ & hoàn"** bị khoá kèm lý do. Trường hợp đặc biệt, hãy liên hệ Bluesim.

Nếu huỷ được, làm đúng thứ tự:

1. Nhấn **"Huỷ & hoàn"**. Mã QR mất hiệu lực, không lấy lại được. Tiền vốn về **ví công ty**, chưa về túi khách.
2. Dòng đó hiện **"CÒN NỢ KHÁCH"**. Bạn **tự chuyển tiền** trả khách qua ngân hàng hoặc cổng thanh toán.
3. Chuyển xong mới nhấn **"Đã hoàn tiền"**.

> **Cẩn thận:** nút **"Đã hoàn tiền"** chỉ **ghi sổ**, không chuyển tiền. Bấm trước khi chuyển là khoản nợ biến mất khỏi danh sách, trong khi khách chưa nhận được gì.

> 📷 *[Cần chụp màn hình: màn SIM đã bán — cột Dung lượng, Hoàn tiền và nút Huỷ & hoàn; che serial và thông tin khách]*

## Cần ngừng bán gấp

Khi ví cạn mà chưa nạp kịp, hoặc Bluesim lỗi hàng loạt: vào **Cài đặt API**, tích **"Ngừng bán eSIM ngay lập tức"** và lưu. Đơn mới bị chặn, đơn đã có không ảnh hưởng. Nhớ bỏ tích khi ổn trở lại.

## Lưu ý & xử lý sự cố

**Khách báo đã chuyển khoản mà chưa thấy eSIM:** mở **Đơn eSIM**, tìm theo mã đơn. Đơn chưa thanh toán nghĩa là hệ thống chưa nhận được tiền, thường do khách ghi sai nội dung chuyển khoản. Hãy đối chiếu sao kê trước rồi mới xác nhận thanh toán ở màn **Quản lý đơn hàng**.

**Khách chuyển thiếu tiền:** trang thanh toán của khách tự đổi mã QR theo phần còn thiếu. Khách chuyển nốt là đơn chạy tiếp.

**Khách thấy báo "giá vừa cập nhật" lúc thanh toán:** giá đã đổi sau khi họ đặt. Hệ thống cố ý bắt khách xem lại, không âm thầm thu số khác.

**Mọi gói đều "chưa bán":** chưa đặt mức giá mặc định, hoặc đã gõ `0`.

**Vừa đổi khoá API xong thì đơn báo không tìm thấy gói:** kho vẫn chứa gói của khoá cũ. Vào **Đồng bộ danh mục** > **"Quét lại từ đầu"**.

**eSIM không có nút nạp thêm dung lượng:** chỉ eSIM bản gốc có gói nạp mới nạp được, và công tắc **"Cho phép khách nạp thêm dung lượng"** phải đang bật. Bản V1 không có tính năng này, khách mua gói mới.

**Nhiều đơn cứ nằm ở "Chờ giao" dù ví còn tiền:** có thể phần chạy tự động của máy chủ đã dừng. Hãy báo kỹ thuật ngay.

**Đừng xoá đơn eSIM đã thu tiền.** Khách sẽ mất đường xem lại mã QR của chính họ.

## Xem thêm

* [3.8. Booking](booking.md) — danh sách đơn chung và nút gửi lại email eSIM.
* [3.18. Vé đối tác](ve-doi-tac.md) — cách bán vé vui chơi, cũng có sổ nợ khách tương tự.
* [Tiền về bất thường](tien-ve-bat-thuong.md) — khi tiền khách chuyển không khớp đơn.
* [1.1. Mã giảm giá](../bang-dieu-khien/ma-giam-gia.md) — mã giảm giá trừ thẳng vào phần lời của bạn.
