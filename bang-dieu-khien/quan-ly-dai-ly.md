# 1.2. Quản lý đại lý

Đại lý là các đối tác **bán hàng thay cho bạn**: công ty du lịch nhỏ, phòng vé, cộng tác viên chuyên nghiệp. Họ nạp tiền vào tài khoản trên hệ thống của bạn, rồi dùng số tiền đó đặt dịch vụ cho khách của họ. Phần họ được hưởng là giá đã trừ chiết khấu, hoặc hoa hồng cộng vào ví, tùy cách website của bạn đang chạy (xem [Phần 5](#phan-5-phan-cap-dai-ly)).

Nói cách khác: thay vì bạn tự đi tìm từng khách lẻ, bạn có một mạng lưới người bán hộ. Đổi lại, họ được mua giá rẻ hơn giá niêm yết.

Mục này là nơi bạn quản lý toàn bộ mạng lưới đó: duyệt ai được vào, cho mỗi người mức chiết khấu bao nhiêu, và xác nhận tiền họ nạp.

> **Đường dẫn:** Menu bên trái > **Quản lý Đại lý**
>
> Các mục con trong menu này:
>
> | Mục con | Dùng để | Xem ở |
> | --- | --- | --- |
> | **Danh sách đại lý** | Xem, thêm, đổi hạng, điều chỉnh ví từng đại lý | Phần 1 |
> | **Báo cáo đại lý** | Doanh thu, lợi nhuận của từng đại lý theo kỳ | Phần 4 |
> | **Cơ sở đại lý**, **Thống kê theo cơ sở** | Chia doanh thu theo từng cơ sở (chỉ hiện ở website có tên miền đối tác) | [1.7. Cơ sở đại lý](co-so-dai-ly.md) |
> | **Phân cấp đại lý** | Cây cấp trên, cấp dưới và tỉ lệ chia hoa hồng | Phần 5 |
> | **Công ty & nhân viên** | Đại lý là công ty, có nhiều nhân viên dùng chung | Phần 6 |
> | **Hạng đại lý** | Đặt mức chiết khấu cho từng cấp bậc | Phần 2 |
> | **Lịch sử nạp tiền** | Xác nhận tiền đại lý chuyển vào | Phần 3 |
> | **Ví cần xử lý** | Đơn đã trừ ví nhưng chưa rõ hãng có xuất hay không | Phần 7 |
> | **Yêu cầu đặt phòng** | Đại lý hỏi phòng chưa mở bán trực tuyến | Phần 8 |
> | **Giữ chỗ nghi spam** | Đại lý giữ chỗ tour rồi bỏ nhiều lần | Phần 9 |
> | **Hướng dẫn sử dụng** | Bản hướng dẫn có sẵn trong trang quản trị | |
>
> Còn hai mục liên quan nằm **ngoài** menu này: **Duyệt nạp tay cho đại lý** (Phần 3) và [**Yêu cầu huỷ đơn**](../khoi-san-pham/yeu-cau-huy-don.md), nằm ngay dưới "Quản lý đơn hàng".

> 📷 _\[Cần chụp màn hình: menu Quản lý Đại lý đang mở, thấy đủ các mục con]_

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Nếu không thấy mục này trong menu, hãy liên hệ đơn vị triển khai. Ngoài ra, menu hiển thị theo phân quyền — nếu đồng nghiệp thấy mà bạn không thấy, tài khoản của bạn chưa được cấp quyền.

Ba phần đầu là việc làm hằng ngày. Các phần sau dùng khi mạng lưới của bạn lớn dần:

1. **Danh sách đại lý** — duyệt đơn xin làm đại lý và theo dõi các đại lý đang hoạt động.
2. **Quản lý hạng đại lý** — thiết lập các cấp bậc (Đồng, Bạc, Vàng…) và mức chiết khấu kèm theo.
3. **Lịch sử nạp tiền** — xác nhận tiền đại lý chuyển vào để cộng vào ví của họ.
4. **Báo cáo đại lý** — ai bán được bao nhiêu, hưởng bao nhiêu.
5. **Phân cấp đại lý** — đại lý tuyển đại lý cấp dưới.
6. **Công ty & nhân viên** — một công ty, nhiều tài khoản nhân viên.
7. **Ví cần xử lý** — các đơn đang treo tiền.
8. **Yêu cầu đặt phòng** — trả lời đại lý hỏi phòng.
9. **Giữ chỗ nghi spam** — xử lý đại lý ôm chỗ.
10. **Giá đại lý nhập ở sản phẩm** — đặt giá riêng cho đại lý ngay trên tour, phòng.

> **Nên làm phần nào trước?** Nếu bạn mới bắt đầu, hãy làm **phần 2 (Hạng đại lý) trước tiên**. Lý do: khi duyệt một đại lý mới, bạn phải xếp họ vào một hạng nào đó. Chưa tạo hạng thì chưa xếp được.

***

## Phần 1: Danh sách đại lý

Đây là màn hình chính, nơi bạn dành nhiều thời gian nhất.

![](../.gitbook/assets/pg015-0.png)

### Theo dõi các chỉ số tổng quan

Bốn thẻ trên cùng cho bạn bức tranh nhanh về cả mạng lưới:

* **Tổng đại lý** — Số đại lý khớp với bộ lọc đang chọn. Người đang chờ bạn duyệt không nằm trong số này.
* **Tổng doanh số** — Doanh số của các đại lý **đang hiện trên trang bạn đang xem**.
* **Tổng số dư** — Tiền **đang nằm trong ví** của các đại lý trên trang đang xem, chưa tiêu. Hiểu đơn giản: đây là tiền họ đã trả cho bạn nhưng chưa dùng hết.
* **Chờ duyệt** — Số đơn xin làm đại lý **đang đợi bạn xử lý**. Đừng để nó nằm đó nhiều ngày, đối tác chờ lâu sẽ bỏ đi tìm nơi khác.

> **Lưu ý:** danh sách dài nhiều trang thì **Tổng doanh số** và **Tổng số dư** đổi theo từng trang. Muốn con số của cả mạng lưới, hãy xem [Báo cáo đại lý](#phan-4-bao-cao-dai-ly) hoặc xuất danh sách ra file rồi cộng.

### Xử lý yêu cầu đăng ký đại lý mới

Khi có người đang chờ, đầu trang hiện dòng **"Có … yêu cầu đăng ký đại lý đang chờ duyệt"** kèm nút **Mở trang duyệt yêu cầu**. Việc duyệt làm ở trang đó, vì mỗi hồ sơ cần được chọn hạng.

> **Lưu ý:** ảnh minh họa phía trên chụp ở bản cũ, khi nút duyệt còn nằm ngay trong màn danh sách. Bản hiện tại đã chuyển sang trang riêng.

**Bước 1 — Mở trang duyệt.** Nhấn **Mở trang duyệt yêu cầu**, hoặc vào **Người dùng > Yêu cầu nâng cấp**. Trang này dùng chung cho hồ sơ xin làm đại lý và hồ sơ xin làm nhà cung cấp, nên hãy nhìn kỹ hồ sơ thuộc loại nào.

**Bước 2 — Xác minh.** Trước khi duyệt, hãy dành 2 phút:

* **Gọi vào số điện thoại họ ghi.** Số không liên lạc được là dấu hiệu xấu rõ ràng nhất.
* **Nhìn tên chủ tài khoản ngân hàng** xem có khớp với tên người/công ty đăng ký không.
* Email dạng công ty thường đáng tin hơn email cá nhân dùng tên lung tung.

**Bước 3 — Chọn hạng rồi duyệt, hoặc từ chối.** Hạng là bắt buộc: chưa chọn hạng thì hệ thống không biết đại lý được hưởng mức nào.

> **Cẩn thận:** duyệt một đại lý nghĩa là bạn cho họ **mua dịch vụ với giá chiết khấu**. Nếu duyệt nhầm một người không đáng tin, họ có thể lấy giá rẻ của bạn rồi bán phá giá ngoài thị trường, làm hỏng chính giá bán lẻ của bạn. Thà từ chối nhầm còn hơn duyệt nhầm — người bị từ chối oan hoàn toàn có thể đăng ký lại.

> 📷 _\[Cần chụp màn hình: trang Người dùng > Yêu cầu nâng cấp, một hồ sơ đại lý đang chờ, thấy ô chọn hạng và nút duyệt]_

### Quản lý danh sách đại lý chính thức

Bảng bên dưới liệt kê các đại lý đã được phê duyệt.

**Tìm và lọc:**

* Ô tìm kiếm — gõ tên, email hoặc số điện thoại.
* **Tất cả hạng đại lý** — xem các đại lý cùng một cấp bậc.
* **Tất cả Sales** — xem các đại lý do một nhân viên Sales phụ trách, hoặc chọn **Chưa có Sales phụ trách** để tìm người đang bị bỏ quên.
* **Hiện cả nhân viên** — mặc định bảng chỉ có đại lý; tích ô này để thấy cả nhân viên của các công ty đại lý.

**Các cột:** ID, Thông tin đại lý, Hạng đại lý, Sales phụ trách, Doanh số, Số dư, Thao tác.

* **Doanh số** tính cho **toàn nhánh**: đơn của chính đại lý, của khách họ giới thiệu và của các cấp dưới.
* **Số dư có thể âm.** Số âm nghĩa là đại lý đang nợ bạn, thường do hoa hồng đã tiêu rồi khách mới huỷ đơn.

> **Mẹo dùng cột "Số dư":** đại lý có số dư gần cạn sắp phải nạp thêm tiền. Đó là lúc thích hợp để gọi điện chăm sóc và giới thiệu chương trình mới. Ngược lại, đại lý có số dư lớn nằm im nhiều tháng là dấu hiệu họ không bán được hàng — nên hỏi thăm xem có vướng mắc gì.

### Các nút trên từng dòng đại lý

| Nút | Dùng để | Điều cần biết |
| --- | --- | --- |
| **Điều chỉnh ví** | Cộng hoặc trừ tay số dư ví | Xem ngay bên dưới |
| **Đổi hạng** | Chuyển đại lý sang hạng khác | Chỉ có ở đại lý Cấp 1. Cấp 2 trở xuống không mang hạng |
| **Khoá / mở khoá hoa hồng** | Tạm ngừng chia tiền cho một đại lý | Họ vẫn đăng nhập và mua hàng được. Cấp dưới của họ không bị ảnh hưởng. Đại lý bị khoá có nhãn **Ngừng hoa hồng** |
| **Sales phụ trách** (biểu tượng) | Giao đại lý cho một nhân viên của bạn chăm sóc | Xem ngay bên dưới |
| **Quản lý ở công ty** | Hiện ở dòng nhân viên, mở công ty của người đó | Xem Phần 6 |
| **Xóa đại lý** | Đưa ra khỏi chương trình | Người đó mất hạng, cấp dưới của họ giữ nguyên. Nếu là công ty thì mọi nhân viên bị khoá và ví riêng của nhân viên được gom về |

#### Điều chỉnh ví

Dùng khi đại lý nộp tiền mặt, khi bạn tặng thưởng, hoặc khi cần sửa một lần cộng nhầm.

1. Nhấn **Điều chỉnh ví** ở dòng của đại lý.
2. Chọn **Cộng thêm vào ví** hoặc **Trừ bớt khỏi ví**.
3. Nhập **Số tiền**, rồi nhìn dòng **Số dư sau điều chỉnh** xem có đúng ý không. Không trừ được quá số dư hiện có.
4. Ghi **Lý do**. Ô này bắt buộc, và **đại lý đọc được** lý do trong lịch sử ví của họ, nên hãy viết lịch sự và rõ ràng.
5. Nhấn **Xác nhận điều chỉnh**. Nếu nút ghi **Gửi duyệt**, website của bạn đang yêu cầu người khác duyệt trước (xem [Duyệt nạp tay](#duyet-nap-tay-cho-dai-ly)).

Nhân viên của công ty đại lý không điều chỉnh ví riêng được; hãy điều chỉnh ví của công ty.

> 📷 _\[Cần chụp màn hình: hộp Điều chỉnh số dư, đang chọn Cộng thêm vào ví, thấy ô số tiền, số dư sau điều chỉnh và ô lý do]_

#### Sales phụ trách

Khi có vài chục đại lý, bạn sẽ muốn mỗi nhân viên của mình lo một nhóm. Gán **Sales phụ trách** là để làm việc đó.

* Sales được giao một đại lý thì phụ trách luôn cấp dưới và nhân viên của đại lý ấy, trừ những tài khoản bạn gán riêng cho người khác.
* Để trống (**Không gán riêng**) thì tài khoản theo Sales của cấp trên hoặc của công ty.
* Muốn một người có tên trong danh sách chọn, hãy cấp cho vai trò của họ quyền **Sales phụ trách đại lý** ở **Người dùng > Quản lý vai trò**.
* Sales làm việc ở **khu đại lý** ngoài website, không cần vào trang quản trị.

### Các tác vụ bổ sung (góc trên bên phải)

**Báo cáo đại lý** — Mở thẳng màn báo cáo ở Phần 4.

**Thêm đại lý** — Nhấn nút này để tự tay thêm một đại lý mà không cần họ gửi yêu cầu đăng ký. Dùng khi bạn đã có sẵn đối tác quen ngoài đời và muốn đưa họ lên hệ thống luôn. Bạn chọn **một tài khoản đã có trên website** và chọn **Hạng đại lý**. Màn này không tạo tài khoản mới, nên nếu đối tác chưa có tài khoản, hãy nhờ họ đăng ký trước.

![](../.gitbook/assets/pg016-0.png)

**Xuất dữ liệu** — Nhấn nút **Export** để trích xuất danh sách đại lý ra file (thường là Excel), phục vụ việc báo cáo hoặc lưu trữ nội bộ.

> **Mẹo:** hãy xuất file này định kỳ mỗi tháng và lưu lại. Đó là bản ghi lịch sử mạng lưới của bạn theo thời gian — rất có ích khi cần nhìn lại ai tăng trưởng, ai đứng im.

{% embed url="https://youtu.be/a8zxaLYcCi4?si=WdXbIPg2X53Y3k3x" %}

***

## Phần 2: Quản lý hạng đại lý

Hạng đại lý là các **cấp bậc** bạn đặt ra, ví dụ Đồng — Bạc — Vàng — Kim Cương. Đại lý bán càng nhiều thì lên hạng càng cao, và hạng càng cao thì chiết khấu càng tốt.

Vì sao cần chia hạng? Vì nó tạo động lực. Một đại lý biết mình chỉ còn thiếu vài triệu doanh số nữa là lên hạng Vàng để hưởng chiết khấu cao hơn sẽ cố gắng đẩy thêm đơn. Bạn không phải thúc giục ai cả — hệ thống hạng tự làm việc đó.

### Tổng quan giao diện Quản lý Hạng Đại lý

![](../.gitbook/assets/pg018-0.png)

Ở màn hình chính của mục này, bạn theo dõi được:

* **Tổng hạng đại lý** — Số cấp bậc bạn đã tạo (ví dụ: Đồng, Bạc, Vàng, Kim Cương là 4 hạng).
* **Đang hoạt động / Không hoạt động** — Hạng nào đang dùng, hạng nào đã tạm ngưng.
* **Tổng user đại lý** — Số đối tác hiện đang thuộc các hạng này.

> **Nên tạo bao nhiêu hạng?** Ba hạng là đủ cho hầu hết doanh nghiệp. Tạo quá nhiều hạng khiến chính bạn rối khi tính chiết khấu, và đại lý cũng không nhớ nổi mình đang ở đâu.

### Cách thêm và thiết lập Hạng Đại lý mới

Nhấn nút **"+ Thêm Hạng Đại lý"**. Hệ thống sẽ yêu cầu nhập các thông tin sau.

#### A. Thông tin cơ bản

* **Tên đại lý** — Đặt tên cho cấp độ này. Ví dụ: _Đại lý Cấp 1_, _Đại lý VIP_, hoặc đơn giản là _Vàng_.
*   **Doanh số tối thiểu & Doanh số tối đa** — Đây là **điều kiện để đại lý đạt được hạng này**. Hai ô này quyết định ai vào hạng nào.

    Ví dụ: hạng Bạc yêu cầu doanh số từ **10.000.000đ** đến **50.000.000đ**. Nghĩa là đại lý bán được trong khoảng đó sẽ được xếp vào hạng Bạc.

    Hạng **thấp nhất** thì để trống ô tối thiểu.

    Nếu bạn **để trống "Doanh số tối đa"**, hệ thống hiểu đây là **hạng cao nhất** — không có trần, bán bao nhiêu cũng vẫn ở hạng này.
* **Hạng gán tay – không tự nâng/hạ theo doanh số** — Tích ô này cho hạng đặc biệt, ví dụ hạng dành riêng cho đối tác chiến lược. Hệ thống sẽ không tự đưa ai vào hay ra khỏi hạng, và hai ô doanh số không còn tác dụng. Trong danh sách, hạng này có nhãn **Gán tay**.
* **Trạng thái** — Đang dùng hay tạm dừng.
* **Ghi chú** — Mô tả thêm về đặc quyền của hạng, để đội ngũ quản trị của bạn dễ nắm bắt. Khách và đại lý không nhìn thấy phần này.

![](../.gitbook/assets/pg019-0.png)

> **Hạng tự lên, tự xuống.** Mỗi ngày một lần, hệ thống xét lại hạng theo doanh số toàn nhánh. Doanh số tụt dưới ngưỡng (ví dụ do đơn lớn bị huỷ) thì đại lý bị hạ hạng. Chỉ đại lý Cấp 1 được xét hạng.

> **Cẩn thận — lỗi hay gặp nhất khi chia hạng:** các khoảng doanh số **không được chồng lấn lên nhau**. Nếu hạng Bạc là 10–50 triệu mà hạng Vàng bạn lại đặt 40–100 triệu, thì đại lý có doanh số 45 triệu sẽ rơi vào vùng nhập nhằng. Hãy đặt liền mạch, không hở không đè: Đồng `0 – 10 triệu`, Bạc `10 – 50 triệu`, Vàng `50 triệu – để trống`.

#### B. Thiết lập Chiết khấu (phần quan trọng nhất)

Đây là phần trực tiếp ảnh hưởng tới lợi nhuận của bạn, nên hãy làm chậm và kiểm tra kỹ.

Hệ thống cho phép tùy chỉnh mức hoa hồng/giảm giá cho đại lý **theo từng loại dịch vụ**, vì mỗi loại có biên lợi nhuận khác nhau — chiết khấu 10% cho tour có thể vẫn lãi, nhưng 10% cho vé máy bay là lỗ nặng.

**Các loại dịch vụ có thể đặt mức riêng:** mọi dịch vụ website của bạn đang bán, ví dụ Tour, Khách sạn, Vé máy bay, Sự kiện, vé vui chơi đối tác, eSIM, Du thuyền.

> **Đừng bỏ sót dịch vụ.** Dịch vụ nào không khai mức thì đại lý bán được nhưng **không được hưởng đồng nào**, và không có cảnh báo. Hai dịch vụ hay bị quên nhất là **Vé máy bay** và **eSIM**. Riêng vé máy bay, mức chỉ tính trên tiền vé, không tính trên tiền hành lý.

**Cơ chế thiết lập:**

* **Mặc định (tất cả)** — Nhập một con số chiết khấu chung áp cho toàn bộ hạng mục đó. Ví dụ: mọi tour đều chiết khấu 8%.
* **Kiểu giá** — Thông thường là **giá niêm yết trừ chiết khấu**. Một số dịch vụ có thêm kiểu cộng: lấy giá gốc rồi cộng thêm một khoản.
* **Đơn vị** — Cách tính thường dùng (tùy dịch vụ còn có thêm kiểu nhân theo số khách hoặc số vé):
  * **Phần trăm (%)** — tính trên giá gốc. Dịch vụ càng đắt, đại lý được giảm càng nhiều.
  * **Số tiền cố định (VND)** — trừ một khoản cố định trên mỗi dịch vụ, không phụ thuộc giá.
* **Chiết khấu theo danh mục** — Đặt mức khác cho cả một **danh mục** (ví dụ "Tour nước ngoài").
* **Mức riêng theo sản phẩm** — Đặt mức cho **đúng một tour, một khách sạn**. Khối này chỉ hiện khi sửa một hạng đã lưu: nhấn **Thêm sản phẩm**, chọn sản phẩm rồi nhập mức. Để trống hoặc tích **Gỡ** là quay về mức chung.
* **Mức riêng theo loại vé đối tác** — Dành cho vé vui chơi của đối tác: chọn khu vui chơi, chọn loại vé (người lớn, trẻ em…) rồi nhập mức. Vé có giá thấp hơn mức này vẫn đặt được, nhưng vé đó không được hưởng.

**Khi nhiều mức cùng áp được, hệ thống chọn thế nào?** Sản phẩm trước, rồi tới danh mục, cuối cùng mới tới mặc định. Sản phẩm thuộc nhiều danh mục thì lấy mức có lợi nhất cho đại lý.

> **Để trống khác với số 0.** Để trống là "dùng mức chung". Nhập `0` là "không cho hưởng gì", tức loại hẳn danh mục hoặc sản phẩm đó khỏi chương trình.

![](../.gitbook/assets/pg019-1.png)

> **Cẩn thận:** trước khi lưu, hãy **lấy máy tính bấm thử một đơn hàng thật**. Giả sử tour giá 5 triệu, chiết khấu 12% là 600 nghìn. Bạn có còn lãi sau khi trừ chi phí vận hành không? Con số chiết khấu gõ vội trong 5 giây sẽ theo bạn suốt hàng trăm đơn hàng sau đó.
>
> **Mẹo:** đừng đặt chênh lệch giữa các hạng quá nhỏ. Nếu hạng Bạc 8% mà hạng Vàng chỉ 8,5%, chẳng ai buồn cố lên hạng. Khoảng cách 2–3% mới đủ tạo động lực.

#### C. Điều chỉnh trên giá đại lý

Khối **"Điều chỉnh trên giá đại lý (giá nhập ở tour / phòng)"** chỉ dùng khi bạn nhập sẵn **Giá đại lý** trên từng tour, từng phòng (xem [Phần 10](#phan-10-gia-dai-ly-nhap-o-san-pham)).

* Chọn **Giảm** hoặc **Tăng**, theo % hay theo số tiền. Để `0` là hạng này mua đúng giá đại lý.
* Tính theo % thì kết quả được làm tròn đến 1.000đ. Ví dụ: giá đại lý 4.500.000đ, giảm 3% thì hạng này trả 4.365.000đ.
* Đơn mua theo giá đại lý **không có hoa hồng** cho bất kỳ ai.

#### D. Giá bán cho khách (nếu website bật)

Khối này quyết định đại lý có được **tự đặt giá bán cho khách** của họ trên đơn hay không:

* **Theo giá niêm yết** — Không cho sửa giá.
* **Tự do – nội bộ** — Cho sửa giá, phần chênh lệch thuộc công ty bạn. Dùng cho nhân viên của chính bạn.
* **Tự do – chênh lệch vào hoa hồng** — Cho sửa giá, phần chênh lệch vào hoa hồng của người bán.

Ô **Tăng tối đa so với giá niêm yết** chặn việc bán quá đắt làm mất uy tín của bạn.

> 📷 _\[Cần chụp màn hình: trang sửa một hạng đại lý, phần Mức riêng theo sản phẩm và khối Điều chỉnh trên giá đại lý]_

### Các thao tác quản trị khác

* **Import / Export** — Dùng để đưa dữ liệu hạng đại lý từ file Excel vào hệ thống, hoặc tải về máy để kiểm tra đối chiếu.
* **Thao tác hàng loạt** — Tích nhiều hạng, chọn **Kích hoạt**, **Vô hiệu hóa** hoặc **Xóa** rồi nhấn **Áp dụng**.
* **Thao tác (cột cuối cùng)** — Sau khi tạo xong, bạn có thể **sửa** (biểu tượng bút chì) hoặc **xóa** các hạng không còn sử dụng.

> **Xóa một hạng:** hệ thống **không cho xóa hạng còn người dùng** và báo rõ còn bao nhiêu tài khoản (cột **Số user** trong bảng cho bạn biết trước). Hãy chuyển họ sang hạng khác rồi mới xóa. Nếu chỉ muốn tạm ngưng, hãy vô hiệu hóa hạng, nhưng nhớ rằng đại lý đang mang hạng bị tắt sẽ hết được hưởng quyền lợi.

***

## Phần 3: Lịch sử nạp tiền

Đại lý muốn đặt dịch vụ thì phải có tiền trong ví. Họ chuyển khoản cho bạn, rồi báo lên hệ thống. Nhưng **hệ thống không tự biết** tiền đã về tài khoản ngân hàng của bạn hay chưa.

Vì vậy quy trình luôn là: **đại lý báo nạp → bạn mở app ngân hàng kiểm tra tiền thật → bạn bấm xác nhận → ví của họ mới được cộng tiền.**

Màn hình này chính là nơi bạn làm bước xác nhận đó.

![](../.gitbook/assets/pg021-0.png)

### Theo dõi các chỉ số tài chính (các thẻ phía trên)

* **Tổng giao dịch** — Tổng số lệnh nạp tiền đã phát sinh, tính cả thành công, đang chờ duyệt và bị từ chối.
* **Tổng tiền nạp** — Tổng tiền nạp của các giao dịch **trên trang đang xem**. Muốn đối chiếu với ngân hàng cả tháng, hãy xuất file thay vì nhìn thẻ này.
* **Đang chờ duyệt** — Số giao dịch mà đại lý đã báo nạp nhưng **bạn chưa kiểm tra tài khoản ngân hàng để xác nhận**. Đây là con số cần bạn hành động mỗi ngày. Để số này tồn đọng nghĩa là có đại lý đã trả tiền mà chưa bán được hàng — họ sẽ gọi điện phàn nàn.
* **Đã xác nhận** — Số giao dịch nạp tiền đã thành công.

Hai thẻ **Đang chờ duyệt** và **Đã xác nhận** cũng chỉ đếm trên trang đang xem. Để chắc chắn không sót lệnh nào, hãy dùng nút lọc **"Đang chờ"** bên dưới.

### Bộ lọc và tìm kiếm (thanh công cụ)

Khi số lượng giao dịch lớn, hai công cụ này giúp bạn không phải cuộn mỏi mắt:

* **Bộ lọc trạng thái** — Nhấn nhanh vào các nút **"Tất cả"**, **"Đang chờ"**, **"Đã xác nhận"**, hoặc **"Đã từ chối"** để lọc danh sách.
* **Ô tìm kiếm** — Nhập tên đại lý hoặc email để xem lịch sử nạp tiền của riêng một đối tác. Dùng khi có đại lý gọi điện hỏi "tiền tôi nạp hôm qua đâu rồi?".

> **Thói quen nên có:** mỗi sáng vào đây, nhấn nút **"Đang chờ"**, xử lý hết rồi mới làm việc khác. Mất 5 phút nhưng giữ được uy tín với toàn bộ mạng lưới.

### Quản lý chi tiết bảng giao dịch

Khi có dữ liệu, bảng này hiển thị:

* **Số tiền nạp & Số dư** — Số tiền họ nạp lần này và số dư còn lại trong ví sau khi nạp.
* **Mã CK (Mã chuyển khoản)** — **Đây là thông tin quan trọng nhất trong cả màn hình.** Đó là dãy ký tự đại lý ghi trong nội dung chuyển khoản. Bạn dùng nó để dò trong lịch sử biến động số dư trên app ngân hàng của công ty, xác định đúng lệnh nào là của ai.
* **Ghi chú** — Nội dung đi kèm giao dịch. Những lần bạn chỉnh ví bằng tay hiện là "Quản trị cộng tiền" hoặc "Quản trị trừ tiền".
* **Trạng thái** — Đang chờ, đã xác nhận hay đã từ chối.
* **Hành động** — Nút **Xác nhận** (đã nhận được tiền, ví đại lý được cộng ngay) hoặc nút từ chối (nếu đại lý báo nạp ảo hoặc ghi sai thông tin).

**Đại lý chuyển thiếu hoặc thừa?** Cạnh nút **Xác nhận** có ô số tiền. Hãy sửa thành số **thực nhận** và ghi lý do. Ví được cộng theo số bạn sửa, còn đại lý thấy cả số đã khai lẫn số được duyệt. Bấm xác nhận hai lần cũng không bị cộng đôi.

> **Quy tắc vàng — không bao giờ được phá:** **CHỈ bấm Xác nhận sau khi đã mở app ngân hàng và nhìn thấy tiền thật về tài khoản.** Đừng bao giờ duyệt chỉ vì đại lý gọi điện nói "em chuyển rồi anh ơi" hay gửi ảnh chụp màn hình. Ảnh chụp màn hình chuyển khoản là thứ dễ làm giả nhất. Bấm Xác nhận là ví họ có tiền tiêu ngay lập tức — và tiền đó là hàng hóa thật của bạn.
>
> **Đối soát thế nào cho nhanh?** Mở app ngân hàng trên điện thoại, mở màn hình này trên máy tính, để cạnh nhau. Với mỗi dòng **"Đang chờ"**, đối chiếu đủ 3 thứ: **số tiền** khớp, **Mã CK** khớp, **thời gian** khớp. Đủ cả ba mới bấm duyệt.

### Các tác vụ quan trọng khác

**Nút "Export" (góc trên phải)** — Xuất toàn bộ lịch sử nạp tiền ra file Excel. Đây là tính năng cần thiết để làm báo cáo tài chính định kỳ hoặc đối soát với kế toán.

> **Mẹo:** cuối mỗi tháng, xuất file này và gửi cho kế toán. Họ sẽ đối chiếu với sao kê ngân hàng. Nếu hai bên khớp nhau, bạn yên tâm là không có lệnh nạp nào bị duyệt nhầm.

### Duyệt nạp tay cho đại lý

Ở công ty nhiều người, để một nhân viên tự cộng tiền vào ví đại lý là rủi ro lớn. Tính năng này buộc mỗi lần **điều chỉnh ví bằng tay** phải qua thêm người duyệt (ví dụ Kế toán rồi tới Giám đốc) thì ví mới thay đổi.

> **Đường dẫn:** Menu bên trái > **Duyệt nạp tay cho đại lý**
>
> Mục này chỉ hiện khi đã cài các bước duyệt và tài khoản của bạn là người được duyệt. Số bên cạnh tên mục là số yêu cầu đang chờ chính bạn.

**Cài các bước duyệt:** vào **Cài đặt > Đơn hàng & bán hàng > Đại lý**, tìm khối **"Duyệt nạp tay cho đại lý"**. Nhấn **Thêm bước**, đặt tên bước, tích các vai trò được duyệt ở bước đó, rồi lưu. Thứ tự từ trên xuống là thứ tự duyệt. Không cài bước nào thì việc điều chỉnh ví có hiệu lực ngay như bình thường.

**Duyệt một yêu cầu:**

1. Mở tab **Chờ tôi duyệt**.
2. Đọc đại lý nào, cộng hay trừ, bao nhiêu, lý do gì, và cột **Tiến trình duyệt**.
3. Nhấn **Duyệt**, hoặc **Từ chối** (phải ghi lý do). Ở bước cuối, hệ thống hỏi lại một lần vì duyệt xong là ví thay đổi ngay.

**Bốn quy tắc cần nhớ:**

* Người gửi yêu cầu không tự duyệt được.
* Mỗi người chỉ duyệt một bước của cùng một yêu cầu.
* Bị từ chối ở bước nào thì yêu cầu kết thúc ở đó, ví không đổi.
* Tiền đại lý **tự chuyển khoản** vẫn xác nhận ở Lịch sử nạp tiền, không đi qua màn này.

> **Vai trò được chọn phải có quyền "Truy cập bảng điều khiển"**, nếu không người duyệt sẽ không vào được trang quản trị.

> 📷 _\[Cần chụp màn hình: màn Duyệt nạp tay cho đại lý, tab Chờ tôi duyệt, một yêu cầu thấy tiến trình duyệt và nút Duyệt / Từ chối]_

***

## Phần 4: Báo cáo đại lý

Danh sách đại lý cho bạn biết tổng từ trước tới nay. Còn khi cần biết **tháng này** ai bán tốt, ai chững lại, dịch vụ nào chạy qua đại lý, hãy mở **Báo cáo đại lý**.

**Bước 1 — Chọn phạm vi:** **Từ ngày đặt**, **Đến ngày**, **Dịch vụ**, **Cấp**, **Hạng**, **Sales phụ trách**, hoặc tìm một đại lý. Tích **Chỉ đại lý có phát sinh** để bỏ qua người không có đơn. Nhấn **Xem**.

**Bước 2 — Chọn cách nhìn:**

* **Tổng quan** — Số đơn, doanh thu, lợi nhuận, top đại lý.
* **Theo đại lý** — Mỗi đại lý một dòng. Bấm vào tên để xem chi tiết: số dư ví, đơn hàng, cấp dưới, sổ hoa hồng.
* **Theo dịch vụ** — So sánh tour, khách sạn, vé…
* **Biểu đồ** — Diễn biến theo thời gian.

**Bước 3 — Nhấn Xuất Excel** nếu cần gửi cho kế toán.

> 📷 _\[Cần chụp màn hình: Báo cáo đại lý, tab Tổng quan, thấy bộ lọc và các thẻ số]_

**Hiểu đúng các con số:**

* **Doanh thu** chỉ gồm đơn đã thanh toán, tính theo **ngày đặt đơn**, không phải ngày đi.
* **Lợi nhuận của đại lý** là hoa hồng, gồm phần đã vào ví và phần đang chờ. Đại lý mua theo giá đã giảm có thể hiện lợi nhuận bằng 0 dù doanh thu cao: họ đã hưởng ngay trong giá mua.
* Đơn do nhân viên của một công ty đặt được tính cho công ty đó.

***

## Phần 5: Phân cấp đại lý

Website chạy theo **một trong hai cách**, và hai cách trả tiền cho đại lý khác hẳn nhau:

| | Đơn cấp | Phân cấp |
| --- | --- | --- |
| Đại lý tự đặt đơn | Được **giảm giá ngay**, không có hoa hồng | Không giảm trực tiếp, nhận **hoa hồng** vào ví |
| Khách do đại lý giới thiệu | Đại lý nhận hoa hồng | Hoa hồng chia cho đại lý và các cấp trên |
| Tuyển cấp dưới | Không | Có |
| Ai mang hạng | Mọi đại lý | Chỉ Cấp 1 |

Bật hoặc tắt ở **Cài đặt > Đơn hàng & bán hàng > Đại lý**, ô **"Bật đại lý phân cấp?"**.

> **Cẩn thận:** ô này đổi **chính sách giá của toàn bộ đại lý ngay lập tức**. Đừng bật tắt để thử trên website đang bán. Hãy thông báo cho đại lý trước khi đổi.

### Xem cây đại lý

Vào **Quản lý Đại lý > Phân cấp đại lý**. Mỗi dòng cho biết đại lý ở cấp mấy, mang hạng gì, chia xuống bao nhiêu phần trăm, có bao nhiêu người bên dưới và doanh số của cả nhánh. Dùng **Mở rộng tất cả**, **Thu gọn tất cả** hoặc **Chỉ xem nhánh này** để dễ nhìn.

Hai thẻ đáng để ý: **Đang khoá hoa hồng** và **Đang chia xuống 0%**. Đại lý chia 0% nghĩa là cấp dưới của họ bán hàng mà không nhận được đồng nào, sớm muộn cũng bỏ.

> 📷 _\[Cần chụp màn hình: màn Phân cấp đại lý, cây mở ra ít nhất 2 cấp, thấy nút Đổi cấp trên và Tỉ lệ chia cho cấp dưới]_

### Tiền chia thế nào?

Ví dụ một đơn có 100.000đ hoa hồng, mỗi cấp chia xuống 60% cho cấp dưới, riêng Cấp 2 chia xuống 50%:

| Người bán | Cấp 1 nhận | Cấp 2 nhận | Cấp 3 nhận |
| --- | --- | --- | --- |
| Cấp 1 | 100.000đ | 0đ | 0đ |
| Cấp 2 | 40.000đ | 60.000đ | 0đ |
| Cấp 3 | 40.000đ | 30.000đ | 30.000đ |

Dù cây sâu bao nhiêu, bạn không bao giờ chi quá 100.000đ cho đơn đó.

### Hai việc bạn làm được ở đây

* **Tỉ lệ chia cho cấp dưới** — Một tỉ lệ chung cho mọi cấp dưới trực tiếp của đại lý đó, không vượt được mức trần trong Cài đặt. Chỉ áp cho đơn mới.
* **Đổi cấp trên** — Chuyển một đại lý, kèm cả nhánh bên dưới, sang cấp trên khác hoặc lên làm Cấp 1.

> **Cẩn thận khi đổi cấp trên:** việc này đổi tiền của **cả nhánh**. Cấp 1 chuyển xuống dưới người khác sẽ mất hạng. Ngược lại, người được đưa lên Cấp 1 mà chưa gán hạng thì cả nhánh hưởng 0đ, nên hãy vào Danh sách đại lý và **Đổi hạng** ngay sau đó.

***

## Phần 6: Công ty & nhân viên

Nhiều đại lý là công ty có 5–10 người cùng bán. Dùng chung một tài khoản thì không biết ai bán đơn nào, và có người nghỉ việc là phải đổi mật khẩu của tất cả. Vì vậy, đại lý Cấp 1 đang mang hạng được **tự tạo tài khoản cho nhân viên** ở khu đại lý của họ. Bạn không phải tạo hộ.

Nhân viên không có hạng và không có hoa hồng riêng: mọi khoản hưởng về ví công ty.

Vào **Quản lý Đại lý > Công ty & nhân viên** để giám sát. Bảng cho biết mỗi công ty có bao nhiêu nhân viên, tiền trong ví và doanh thu 30 ngày. Nhấn **Chi tiết** để làm các việc sau:

* **Tắt công ty** — Mọi nhân viên bị khoá, ví riêng của họ được gom về công ty. Phải ghi lý do. Khi **Bật lại công ty**, nhân viên **không** tự mở khoá, bạn phải mở từng người.
* **Trần số nhân viên** — Giới hạn riêng cho công ty này. Để trống là theo cài đặt chung.
* **Chế độ ví** — **Ví chung** (nhân viên tiêu ví công ty) hoặc **Ví riêng từng nhân viên** (công ty chuyển tiền cho từng người). Đổi từ ví riêng về ví chung sẽ thu hết số dư của nhân viên về công ty.
* **Khoá / Mở khoá** một nhân viên — Người bị **bạn** khoá thì công ty không tự mở được.

> 📷 _\[Cần chụp màn hình: trang chi tiết một công ty đại lý, thấy chế độ ví, trần số nhân viên và bảng nhân viên]_

> **Thấy cảnh báo "Công tắc đang TẮT"?** Tính năng nhân viên đang tắt cho cả website. Bật ở **Cài đặt > Đơn hàng & bán hàng > Đại lý**, khối "Công ty đại lý & nhân viên".

***

## Phần 7: Ví cần xử lý

Với vé máy bay, eSIM, phòng của đối tác, hệ thống **trừ ví trước rồi mới gọi sang hãng**. Hãng từ chối rõ ràng thì tiền tự hoàn. Nhưng đôi khi hãng trả lời chậm hoặc mất kết nối, không ai biết vé đã xuất hay chưa. Những đơn đó nằm ở đây, chờ người kiểm tra.

> **Nên xem màn này mỗi ngày.** Mỗi dòng là tiền thật của đại lý đang bị treo.

1. Đọc cột **Lý do cần xem** và số **Tiền ví đang giữ**.
2. **Tra với hãng trước** (gọi điện hoặc xem trang của hãng) xem đơn đã xuất chưa.
3. Chọn một trong hai:
   * Hãng **đã xuất hoặc đã giữ chỗ** → nhấn **Đã xử lý**. Tiền giữ nguyên, đơn rời danh sách.
   * Hãng **không có đơn này** → nhấn **Hoàn về ví đã trả**. Tiền về đúng ví đã trừ.

> **Cẩn thận:** hoàn tiền rồi thì không có nút lấy lại. Hoàn cho một đơn mà vé đã xuất nghĩa là bạn mất trắng tiền vé.

Đại lý báo một đơn mà bạn không thấy trong danh sách? Nhập số đơn vào ô tra cứu rồi nhấn **Tra**.

> 📷 _\[Cần chụp màn hình: màn Ví cần xử lý có ít nhất một đơn, thấy cột lý do và hai nút xử lý]_

***

## Phần 8: Yêu cầu đặt phòng

Phòng chưa nhập đủ giá và số lượng thì đại lý không đặt ngay được. Thay vào đó, họ gửi yêu cầu và được hứa xác nhận **trong vòng 60 phút**. Yêu cầu nằm ở màn này.

1. Mở tab **Cần xử lý**, đọc khách sạn, loại phòng, ngày và số khách.
2. **Gọi cho khách sạn** hỏi phòng và giá.
3. Mở phần **Xác nhận / báo hết phòng**:
   * Còn phòng: nhập **Tổng tiền đại lý trả** cho cả đơn, **Giữ giá đến** lúc nào, rồi nhấn **Xác nhận còn phòng**.
   * Hết phòng: ghi chú cho đại lý rồi nhấn **Hết phòng**.
4. Đại lý nhận thông báo và tự bấm **Đặt đơn hàng** để thanh toán. Bạn cũng có thể bấm **Đặt đơn hàng** để đặt hộ họ.

> **Số tiền bạn nhập là số cuối cùng.** Hệ thống không trừ thêm chiết khấu của hạng, nên hãy nhập đúng giá muốn thu.

| Trạng thái | Nghĩa là |
| --- | --- |
| **Chờ Sales xác nhận** | Chưa ai trả lời, cần xử lý ngay |
| **Còn phòng — đặt được** | Đã báo giá, chờ đại lý đặt |
| **Đã đặt đơn** | Đại lý đã tạo đơn |
| **Hết hạn giữ giá** | Quá giờ mà đại lý chưa đặt |
| **Hết phòng** | Đã báo hết phòng |

Sales phụ trách đại lý cũng trả lời được các yêu cầu này ngay ở khu đại lý.

> 📷 _\[Cần chụp màn hình: màn Yêu cầu đặt phòng, phần Xác nhận / báo hết phòng đang mở]_

***

## Phần 9: Giữ chỗ nghi spam

Đại lý được giữ chỗ tour mà chưa trả tiền. Có người lợi dụng: giữ, để hết hạn, rồi lại giữ tiếp, khiến khách thật không mua được. Hệ thống đếm giúp bạn và gắn cờ khi một đại lý giữ đi giữ lại **cùng một tour, cùng ngày khởi hành** mà không thanh toán (mặc định từ 3 lượt).

Ở tab **Chờ xem xét**, xem các lượt giữ rồi chọn:

* **Bỏ qua** — Đại lý có lý do chính đáng. Nếu họ tiếp tục, cờ sẽ quay lại.
* **Cấm giữ tour này** — Đại lý không giữ chỗ tour đó được nữa, ở mọi ngày. Họ vẫn đặt và **thanh toán ngay** được, và lượt đang giữ không bị huỷ. Muốn bỏ cấm, vào tab **Đang cấm** và nhấn **Gỡ cấm**.

> **Hãy gọi điện trước khi cấm.** Nhiều khi đại lý đang chờ một đoàn khách chốt danh sách. Một cuộc gọi vừa giữ được đối tác, vừa có thể chốt được đơn.

Số lượt bị gắn cờ, thời gian giữ và công tắc giữ chỗ nằm ở **Cài đặt > Đơn hàng & bán hàng > Đại lý**, khối "Giữ chỗ của đại lý".

> 📷 _\[Cần chụp màn hình: màn Giữ chỗ nghi spam, tab Chờ xem xét, thấy nút Cấm giữ tour này và Bỏ qua]_

***

## Phần 10: Giá đại lý nhập ở sản phẩm

Bình thường, giá của đại lý được **tính ra** từ giá bán lẻ trừ chiết khấu của hạng. Nếu bạn đã có sẵn bảng giá đại lý, hãy nhập thẳng con số đó vào sản phẩm.

* **Tour** — Mở form sửa tour, phần giá: ô **Giá đại lý / khách**. Tour chia theo loại khách (người lớn, trẻ em…) thì có ô giá đại lý cạnh từng loại.
* **Phòng khách sạn** — Mở form sửa phòng: ô **Giá đại lý / đêm**. Bên cạnh là ô **Giá nhập / đêm**, chỉ quản trị thấy, dùng để bạn theo dõi lãi.

Giá mỗi hạng phải trả = giá đại lý, cộng hoặc trừ mức **Điều chỉnh trên giá đại lý** của hạng đó (Phần 2, mục C).

**Ba điều dễ nhầm:**

* **Để trống** thì đại lý mua như cũ, theo chiết khấu của hạng.
* **Ngày có giá bán riêng** (lễ, Tết) phải nhập giá đại lý riêng cho ngày đó: với tour là ô **Giá đại lý riêng ngày này** trong lịch khởi hành, với phòng là trong **Lịch giá phòng**. Quên nhập thì ngày đó quay về cách tính cũ; lịch tour đánh dấu **Thiếu giá ĐL** để nhắc bạn.
* Hệ thống cảnh báo **"Giá đại lý đang cao hơn giá bán lẻ."** khi bạn gõ nhầm. Hãy kiểm tra lại số 0.

Giá này chỉ áp trong khu đại lý. Khách lẻ và nhà cung cấp không nhìn thấy.

> 📷 _\[Cần chụp màn hình: form sửa tour, phần giá, thấy ô Giá đại lý / khách]_

***

## Lưu ý & xử lý sự cố

**Đại lý báo đã chuyển tiền nhưng bạn không tìm thấy trong app ngân hàng.** Chuyển khoản khác ngân hàng đôi khi mất vài phút đến vài giờ, đặc biệt vào cuối tuần hay ngoài giờ hành chính. Hãy đợi và kiểm tra lại. Nếu qua một ngày vẫn không thấy, yêu cầu đại lý gửi **ảnh chụp biên lai có mã giao dịch của ngân hàng** — rồi vẫn phải tự kiểm tra lại tài khoản, đừng duyệt dựa trên ảnh.

**Bạn lỡ tay xác nhận nhầm một lệnh nạp ảo.** Ví đại lý đã được cộng tiền. Vào **Danh sách đại lý**, nhấn **Điều chỉnh ví** ở dòng của họ, chọn **Trừ bớt khỏi ví** và ghi rõ lý do. Hãy làm ngay: hệ thống không cho trừ quá số dư, nên nếu họ đã tiêu mất tiền thì bạn chỉ còn cách liên hệ để đòi lại.

**Đại lý phàn nàn chiết khấu thấp hơn thỏa thuận.** Kiểm tra theo thứ tự: (1) họ đang ở **hạng** nào — vào Danh sách đại lý xem cột Hạng; (2) hạng đó đặt chiết khấu bao nhiêu cho **loại dịch vụ** họ vừa đặt; (3) sản phẩm đó có **mức riêng theo sản phẩm** hoặc **chiết khấu theo danh mục** đè lên mức mặc định không; (4) sản phẩm có nhập sẵn **Giá đại lý** không. Nguyên nhân thường nằm ở bước 3 và 4.

**Đại lý đã bán nhiều nhưng vẫn chưa lên hạng.** Xem lại **Doanh số tối thiểu** của hạng cao hơn — có thể họ chưa đạt ngưỡng. Hệ thống chỉ tính đơn đã thanh toán, xác nhận hoặc hoàn tất, và mỗi ngày mới xét hạng một lần. Cũng kiểm tra xem họ có đang ở hạng **Gán tay** không: hạng này không tự thay đổi.

**Không thấy đơn xin làm đại lý nào dù có người báo đã đăng ký.** Kiểm tra thẻ **"Chờ duyệt"** ở trên cùng. Nếu số là 0 mà họ vẫn khẳng định đã gửi, có thể họ đăng ký chưa xong (thoát giữa chừng) hoặc dùng nhầm form đăng ký tài khoản khách thường. Hãy nhờ họ làm lại và chụp màn hình thông báo thành công.

**Sửa chiết khấu xong nhưng đại lý vẫn thấy giá cũ.** Bảo họ nhấn **Ctrl + F5** để tải lại trang hoàn toàn. Trình duyệt thường giữ bản cũ để hiển thị cho nhanh.

**Đại lý giới thiệu khách nhưng không có hoa hồng.** Mở **Cài đặt > Đơn hàng & bán hàng > Đại lý**, khối "Hoa hồng tính cho đơn nào". Ở kiểu **Theo đơn** (mặc định), khách phải đi qua link hoặc gõ mã của đại lý **ngay ở lần đặt đó**; khách cũ tự vào website mua thì không tính.

**Bấm nút nhưng hệ thống từ chối.** Tài khoản của bạn có thể chỉ được **xem**. Quyền xem, tạo, sửa, xóa đại lý được cấp riêng ở **Người dùng > Quản lý vai trò**.

**Một dịch vụ biến mất khỏi khu đại lý.** Kiểm tra khối "Dịch vụ bán cho đại lý" trong Cài đặt đại lý: dịch vụ bỏ tích sẽ ẩn với mọi đại lý, còn trang bán cho khách lẻ không đổi.

**Lượt giữ chỗ hết giờ mà chỗ không tự trả lại.** Nếu màn Giữ chỗ nghi spam báo tác vụ tự hủy không chạy, hãy gửi nguyên câu báo đó cho đơn vị triển khai.

**Bạn không thấy mục Hạng đại lý hoặc Lịch sử nạp tiền.** Các màn hình này nằm trong nhóm chức năng đại lý và hiển thị theo phân quyền cũng như theo cấu hình website. Nếu không thấy, hãy liên hệ quản trị viên hoặc đơn vị triển khai.

## Xem thêm

* [1. Bảng điều khiển](./) — theo dõi doanh thu tổng, bao gồm cả phần do đại lý mang về.
* [1.1. Mã giảm giá](ma-giam-gia.md) — dành cho khách lẻ. Đại lý nên dùng chiết khấu theo hạng, không nên dùng mã giảm giá.
* [Chương trình đại lý](../chuong-trinh-dai-ly.md) — trang hướng dẫn viết cho chính đại lý, bạn có thể gửi thẳng cho họ.
* [1.7. Cơ sở đại lý](co-so-dai-ly.md) — chia doanh thu theo từng cơ sở, mỗi cơ sở một tên miền.
* [Yêu cầu huỷ đơn](../khoi-san-pham/yeu-cau-huy-don.md) — duyệt khi đại lý xin huỷ đơn đã thanh toán.
* [1.3. Quản lý Affiliate](quan-ly-affiliate.md) — mô hình cộng tác viên giới thiệu, nhẹ nhàng hơn đại lý.
