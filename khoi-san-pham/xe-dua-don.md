# 3.23. Xe đưa đón

Mục **Xe đưa đón** giúp bạn bán **xe riêng có tài xế** giữa sân bay và khách sạn hoặc nhà của khách, theo cả hai chiều.

Bạn không cần có xe. Giá và xe lấy trực tiếp từ hãng **TravelThru**: khách trả tiền cho bạn, hệ thống tự đặt xe với hãng, theo dõi chuyến và báo thông tin tài xế cho khách.

> **Đường dẫn:** Menu bên trái > **Xe đưa đón**

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Xem phần [Bật tính năng](#bat-tinh-nang) bên dưới.

> **Đừng nhầm với mục "Xe".** Hai mục này khác nhau hoàn toàn:
>
> * [**Xe**](xe.md) = xe **của chính bạn**, bạn tự nhập từng chiếc, tự đặt giá.
> * **Xe đưa đón** (trang này) = xe **của hãng TravelThru**, không phải nhập xe nào, giá hỏi trực tiếp hãng theo từng chuyến.

> 📷 *[Cần chụp màn hình: menu Xe đưa đón đang mở, thấy đủ các mục con]*

## Trong mục này có gì?

* **Đơn xe** — danh sách chuyến và những đơn đang cần người xử lý.
* **Thử hỏi giá** — xem trước giá hãng, giá bán và lãi của một tuyến. Không tạo đơn.
* **Phiếu hoàn** — các khoản cần chuyển trả khách.
* **Đối soát tháng** — so đơn của bạn với bảng kê của hãng.
* **Nhật ký API** — lịch sử trao đổi với hãng, dùng khi cần tra lỗi.
* **Cài đặt** — tài khoản hãng, mức lãi và nút mở bán.

> **Thiếu vài mục?** Có ba quyền riêng cho mục này: xem, quản lý và hoàn tiền. Menu chỉ hiện những mục bạn có quyền.

## Bật tính năng <a href="#bat-tinh-nang" id="bat-tinh-nang"></a>

1. Vào **Kho Ứng Dụng**, tìm ô **Xe đưa đón sân bay**.
2. Nếu ô ghi **Chưa cài đặt**, nhấn **Cài đặt**.
3. Nếu ô ghi **Chưa kích hoạt**, website chưa được cấp quyền dùng. Hãy liên hệ đơn vị triển khai.

Tính năng này **có tính phí**, giá ghi ngay trên ô ứng dụng.

> **Cài xong khách vẫn chưa thấy trang đặt xe.** Đây là chủ ý: bạn phải cài đặt đủ rồi tự nhấn **Mở bán cho khách**.

## Cài đặt trước khi mở bán

Vào **Xe đưa đón** > **Cài đặt**. Đầu trang có danh sách **Điều kiện mở bán**, dòng nào chưa đạt thì ghi rõ còn thiếu gì.

### Bước 1: Khai tài khoản hãng xe

Ở khung **Tài khoản hãng xe**:

* **Môi trường** — chọn **Thật (bán cho khách)** khi bán. Ở **Thử nghiệm**, hãng không điều xe thật.
* **Mã tài khoản** và **Khoá bí mật** — do hãng cấp. Mỗi môi trường có bộ khoá riêng.

Nhấn **Lưu cài đặt** trước, sau đó mới nhấn **Kiểm tra kết nối**. Đổi khoá hay đổi môi trường thì phải kiểm tra lại.

### Bước 2: Đặt mức lãi

Ở khung **Mức lãi**, nhập **Mức chung**. Giá khách thấy = giá hãng cộng mức lãi, làm tròn lên 1.000₫.

* Chưa nhập mức nào thì **khách không thấy xe**. Muốn bán đúng giá hãng, hãy nhập `0`.
* Nhấn **Thêm mức riêng** để đặt lãi khác cho một quốc gia hoặc một sân bay. Mức hẹp hơn được dùng: sân bay, rồi quốc gia, rồi mức chung.

### Bước 3: Đặt quy tắc bán hàng

| Ô | Dùng để làm gì |
| --- | --- |
| Đặt trước giờ đón ít nhất | Số giờ tối thiểu, để kịp nhận tiền và xử lý khi hãng từ chối |
| In hạn huỷ cho khách sớm hơn hạn của hãng | Ví dụ để 60 phút: hãng cho huỷ tới 10:00 thì khách thấy 09:00 |
| Giá hãng thấp nhất được bán | Hãng báo thấp hơn mức này thì coi là báo nhầm, xe không hiện |
| Chỉ bán ở các nước | Để trống = mọi nước hãng có xe |
| Người nhận báo khẩn | Email nhận tin khi chuyến gặp sự cố |
| Email gửi cho hãng xe | Dùng email của bạn, để hãng không gửi thư thẳng cho khách |

> **Người nhận báo khẩn phải là hộp thư có người đọc thường xuyên.** Khách đứng ở sân bay mà không có xe là chuyện gấp. Để trống thì thư về email quản trị.

### Bước 4: Kiểm tra khoá Google Maps

Khách gõ địa chỉ rồi chọn trong danh sách gợi ý của Google. Thiếu khoá Google Maps thì khách không nhập được địa chỉ. Khoá này nằm ở **Cài đặt chung**, phần bản đồ. Nhờ đơn vị triển khai nếu bạn chưa có.

### Bước 5: Thử hỏi giá

Vào **Thử hỏi giá**, nhập một tuyến như khách rồi nhấn **Hỏi giá**. Bảng kết quả cho biết giá hãng, giá bán, lãi, hạn huỷ, và khách có thấy xe đó không. Xe nào khách không thấy thì có ghi lý do.

> 📷 *[Cần chụp màn hình: trang Thử hỏi giá đã có bảng kết quả]*

### Bước 6: Mở bán

Đủ điều kiện thì nút **Mở bán cho khách** bấm được. Từ lúc này khách trả tiền thật và hệ thống đặt xe thật.

Sau đó thêm trang đặt xe vào menu website, xem [4.6. Menu](../khoi-he-thong/menu.md). Đường dẫn ghi ở ô **Đường dẫn trang khách**.

Muốn dừng thì nhấn **Ngừng bán**. Đơn đã đặt vẫn chạy bình thường.

> 📷 *[Cần chụp màn hình: đầu trang Cài đặt, thấy danh sách "Điều kiện mở bán" và nút "Mở bán cho khách"]*

## Khách đặt xe như thế nào

1. Khách chọn chiều **Từ sân bay về** hoặc **Ra sân bay**, chọn sân bay, địa chỉ, ngày giờ, số khách và vali, rồi nhấn **Tìm xe**.
2. Khách chọn xe, điền tên người đi, số điện thoại, email và chuyến bay.
3. Khách thanh toán. Khi đơn **thu đủ tiền**, hệ thống tự đặt xe với hãng.
4. Khách nhận email xác nhận và thông tin tài xế.

Giờ đón luôn là **giờ tại sân bay**, không phải giờ Việt Nam. Hãy nhớ điều này khi tư vấn chuyến ở nước ngoài.

## Theo dõi đơn xe

Vào **Đơn xe**, trang mở sẵn ở nhóm **Cần người**. Mỗi sáng bạn chỉ cần xem nhóm này trước.

Các nhóm khác: **Đang đặt**, **Sắp chạy**, **Đang huỷ**, **Đã huỷ, chờ chuyển tiền**, **Hoàn thành**, **Bộ kiểm hằng ngày**, **Tất cả**.

**Bộ kiểm hằng ngày** là danh sách hệ thống tự soát mỗi sáng: đơn nào chưa kết thúc đúng, như thu tiền mà không có xe, hoặc huỷ mà chưa hoàn, sẽ nằm ở đây.

Trang này chỉ để xem. Muốn xử lý, nhấn **Mở màn đặt xe** ở dòng đơn đó.

> 📷 *[Cần chụp màn hình: trang Đơn xe, nhóm "Cần người"]*

### Các đơn cần người và cách xử lý

| Tình trạng | Bạn làm gì |
| --- | --- |
| **Chưa rõ hãng đã nhận** | **Gọi hãng trước**, đọc mã tham chiếu. Hãng đã nhận thì dán mã chuyến và nhấn **Ghi nhận chuyến này**. Hãng chưa nhận thì ghi tên người xác nhận rồi nhấn **Hãng xác nhận chưa nhận, đặt lại** |
| **Hãng từ chối** | Đọc lý do, sửa nguyên nhân rồi nhấn **Đặt lại với hãng** |
| **Chờ người quyết** | Hệ thống dừng lại hỏi bạn. Đọc lý do, chấp nhận thì nhấn **Vẫn đặt** |
| **Hãng ghi khác đơn** | Gọi hãng kiểm tra, ghi kết quả rồi nhấn **Đã kiểm với hãng** |
| **Hãng tự huỷ** | Gọi hãng xin nhận lại chuyến. Không được thì gọi báo khách và hoàn tiền |
| **Huỷ bị kẹt** | Nhấn **Hỏi lại và gửi lại lệnh huỷ**, hoặc gọi hãng |

> **Tuyệt đối không đặt lại khi đơn "Chưa rõ hãng đã nhận" mà chưa gọi hãng.** Có thể hãng đã nhận rồi. Đặt lại là khách có hai xe và bạn trả tiền hai lần.

### Khách thu tiền ngoài hệ thống

Khách trả tiền mặt tại quầy thì nhấn **Xác nhận đã thu đủ, đặt xe** và ghi rõ đã thu ở đâu. Nút này chỉ cho phép đặt xe, **không sửa** số tiền đã thu trên đơn.

### Sửa thông tin chuyến

Khung **Sửa thông tin chuyến** cho sửa tên, số điện thoại, email, chuyến bay và ghi chú cho tài xế, rồi nhấn **Lưu và gửi hãng**.

Không đổi được giờ đón, xe và giá. Khách đổi giờ đón thì phải huỷ chuyến rồi đặt đơn mới.

## Huỷ chuyến

**Khách tự huỷ** được trên trang đơn của họ, trong hạn huỷ miễn phí. Quá hạn thì khách phải gọi cho bạn.

**Bạn huỷ giúp khách** ở màn đặt xe:

1. Chọn số tiền hoàn: tự nhập, hoặc chọn sẵn theo phần trăm.
2. Ghi **Lý do**. Khách không thấy dòng này.
3. Điền tài khoản nhận tiền nếu đã hỏi khách.
4. Nhấn **Huỷ chuyến**.

> **Chưa chuyển tiền hoàn trước khi hãng xác nhận đã huỷ.** Hệ thống tự hỏi lại hãng 2 phút một lần. Hoàn sớm mà hãng chưa huỷ thì khách vừa có tiền vừa có xe.

Khách khiếu nại **sau khi đã đi**, dùng khung **Hoàn tiền sau chuyến (khiếu nại)**. Khung này chỉ mở trong 7 ngày tính từ giờ đón.

## Phiếu hoàn

1. Vào **Phiếu hoàn** > tab **Chờ chuyển tiền**.
2. **Chuyển tiền cho khách trước**, theo tài khoản ghi trên phiếu.
3. Nhập mã giao dịch rồi nhấn **Đã hoàn**.

* Phiếu ở **Chờ chốt số**: kiểm lại số tiền, nhấn **Chốt số hoàn** rồi mới chuyển.
* Phiếu hoàn về **Ví đại lý**: hệ thống tự cộng ví, bạn không phải chuyển khoản.
* Thấy dòng đỏ báo **tên chủ tài khoản khác tên người đặt**: gọi khách xác minh trước khi chuyển.
* Đơn do chính bạn đặt thì phải nhờ người khác xử lý phiếu.

## Đối soát tháng

1. Chọn **Tháng**, chọn file bảng kê hãng gửi (CSV hoặc Excel), nhấn **Tải lên**.
2. Kiểm lại các cột hệ thống chọn sẵn: mã chuyến, số tiền, loại tiền.
3. Nhấn **So với đơn của site**.

Kết quả cho biết tổng thu, tổng hoàn, tổng hãng tính và lãi. Bên dưới là ba danh sách cần xem: **Hãng tính, site không có đơn**, **Site có chuyến, hãng không tính** và **Số tiền lệch**. Nhấn **Tải Excel** để gửi hãng hoặc kế toán.

## Lưu ý & xử lý sự cố

**Nút "Mở bán cho khách" bị mờ.** Còn thiếu điều kiện. Câu bên cạnh nút ghi đúng thứ còn thiếu.

**Trang báo "đã tự ngừng bán".** Nhiều đơn liên tiếp gặp lỗi với hãng nên hệ thống tự dừng để không nhận thêm tiền của khách. Làm việc với hãng, nhấn **Kiểm tra kết nối**, rồi nhấn **Mở bán lại**. Các đơn liệt kê ở đó vẫn phải xử lý riêng.

**Báo "Đang chặn mọi lệnh đặt, sửa và huỷ xe".** Dữ liệu được chép từ website khác, hoặc website vừa đổi tên miền. Nếu đây là website thật, nhập lại khoá bí mật rồi lưu.

**Thử hỏi giá báo hãng chưa có xe.** Kết nối vẫn tốt, chỉ là hãng không có xe cho tuyến hoặc giờ đó. Thử giờ khác.

**Không sửa hay xoá được đơn ở "Quản lý đơn hàng".** Đơn đã thu tiền hoặc đã gửi hãng thì chỉ xử lý được ở màn đặt xe, để không xảy ra chuyện xoá đơn mà xe vẫn chạy.

**Phiếu hoàn nằm mãi không ai xử lý.** Có thể chưa ai được cấp quyền hoàn tiền. Vào [Quản lý vai trò](../khoi-he-thong/nguoi-dung.md), ở nhóm **Xe đưa đón sân bay**, tích quyền **Hoàn tiền đơn xe đưa đón sân bay** cho vai trò của người phụ trách.

## Xem thêm

* [3.12. Xe](xe.md) — cho thuê xe của chính bạn
* [3.22. Dịch vụ sân bay](dich-vu-san-bay.md)
* [3.6. Vé máy bay BGT](ve-may-bay-bgt.md)
* [3.8. Booking](booking.md)
* [Tiền về bất thường](tien-ve-bat-thuong.md)
* [Hướng dẫn cài đặt](../khoi-he-thong/huong-dan-cai-dat.md)
