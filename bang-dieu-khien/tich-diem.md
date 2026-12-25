# 1.6. Tích điểm

Giữ một khách cũ quay lại thường dễ hơn tìm một khách mới. Tích điểm là lý do để họ quay lại: mỗi lần đặt dịch vụ, khách được cộng điểm; lần sau, họ dùng điểm để **trừ tiền**.

Bạn còn có thể chia khách thành các **hạng thành viên** (Bạc, Vàng, Kim cương…). Khách chi tiêu càng nhiều thì hạng càng cao và được giảm giá càng nhiều.

> **Đường dẫn:** Menu bên trái > **Tích điểm**
>
> Trong menu này có 4 mục con:
>
> - **Sổ giao dịch điểm** — ai được cộng, ai đã dùng, khi nào.
> - **Cộng/trừ điểm thủ công** — tặng điểm hoặc sửa sai.
> - **Hạng thành viên** — tạo hạng và mức giảm giá.
> - **Khách hàng theo hạng** — xem khách nào đang ở hạng nào.

> **Lưu ý:** Tính năng này có thể chưa được bật trên website của bạn. Nếu không thấy trong menu, hãy xem [Kho ứng dụng](../khoi-he-thong/kho-ung-dung.md) hoặc liên hệ đơn vị triển khai.

> 📷 _\[Cần chụp màn hình: trang Sổ giao dịch điểm]_

## Bước 1: Cài đặt quy tắc tích điểm

> **Đường dẫn:** Menu bên trái > **Cài đặt** > **Tích điểm khách hàng**

Nên tính kỹ trước khi bật, vì **điểm là tiền**: mỗi điểm khách đang giữ là một khoản bạn sẽ phải giảm cho họ sau này.

**1 điểm trừ được bao nhiêu tiền?** Nên để **1.000** cho dễ nhớ: 1 điểm bằng 1.000đ.

**Khách được cộng bao nhiêu điểm?** Ở phần **"Áp dụng cho mọi dịch vụ"**, chọn một trong hai cách:

- **Theo % giá trị đơn** — mặc định là 1%.
- **Theo mức chi tiêu** — cứ chi bao nhiêu tiền thì được một số điểm.

> **Ví dụ:** Đơn 5.000.000đ, cộng 1%, 1 điểm bằng 1.000đ. Khách được **50 điểm**, lần sau trừ được **50.000đ**.

**Quy tắc riêng theo loại dịch vụ** — dùng khi có dịch vụ lãi ít, chẳng hạn vé máy bay, và bạn muốn cộng ít điểm hơn. Để trống thì theo quy tắc chung.

**Điểm được trả tối đa bao nhiêu phần trăm của đơn?** Mặc định là **50**, nghĩa là khách vẫn phải trả ít nhất một nửa bằng tiền. Nhập 100 là cho phép trả toàn bộ đơn bằng điểm.

**Mỗi lần dùng phải từ bao nhiêu điểm trở lên?** Đây là **số điểm**, không phải số tiền. Nhập 0 là không giới hạn.

Cuối cùng, chọn **Có** ở ô **"Bật tính năng tích điểm?"** (và **"Bật hạng thành viên?"** nếu muốn dùng hạng), rồi lưu lại.

> **Mẹo:** Trên trang cài đặt có dòng ví dụ tự tính lại theo số bạn vừa nhập. Hãy đọc dòng đó trước khi lưu để chắc rằng kết quả đúng ý mình.

> 📷 _\[Cần chụp màn hình: trang cài đặt Tích điểm khách hàng]_

## Khi nào khách được cộng điểm?

Đây là phần khách hay hỏi nhất:

- Điểm được cộng khi đơn chuyển sang **Đã thanh toán** hoặc **Hoàn thành**. Mới đặt cọc hoặc trả một phần thì **chưa** có điểm.
- Riêng **xe đưa đón sân bay** chỉ cộng khi đơn đã **Hoàn thành**.
- Khách phải **đăng nhập** khi đặt. Đặt mà không có tài khoản thì không được điểm.
- Tài khoản **đại lý** không được cộng điểm, vì họ đã có giá riêng.
- Đơn bị **huỷ**: hệ thống trả lại điểm khách đã dùng và thu hồi điểm đã cộng từ đơn đó. Nếu khách đã tiêu mất số điểm đó, hệ thống chỉ thu phần còn lại, không để số dư âm.

## Khách dùng điểm ở đâu?

- **Trừ tiền:** ở trang thanh toán, khách nhập **"Số điểm muốn dùng"** rồi nhấn **"Áp dụng"**.
- **Xem điểm:** trong tài khoản, mục **"Điểm thưởng của tôi"**.
- **Xem hạng:** trong tài khoản, mục **"Hạng thành viên"** (chỉ có khi bạn bật hạng).

## Sổ giao dịch điểm

Dùng khi khách hỏi "sao điểm của tôi lại là số này?". Gõ **tên, email hoặc số điện thoại** của khách, nhấn **"Tìm kiếm"**, bạn sẽ thấy từng lần thay đổi, đơn hàng liên quan và số dư sau mỗi lần.

| Loại | Nghĩa là |
|---|---|
| **Tích điểm** | Được cộng từ một đơn |
| **Sử dụng điểm** | Khách đã dùng để trừ tiền |
| **Hoàn điểm** | Đơn bị huỷ, trả lại điểm khách đã dùng |
| **Thu hồi điểm** | Đơn bị huỷ, lấy lại điểm đã cộng |
| **Điều chỉnh thủ công** | Nhân viên cộng hoặc trừ tay |

## Cộng/trừ điểm thủ công

Dùng để tặng điểm sinh nhật, xin lỗi khách, hoặc sửa một lần cộng nhầm.

1. Vào **Cộng/trừ điểm thủ công**, chọn khách hàng.
2. Nhấn **"Xem số dư"** để biết khách đang có bao nhiêu điểm.
3. Nhập **"Số điểm"**: số dương là cộng, số âm là trừ. Ví dụ `100` hoặc `-50`.
4. Ghi **"Lý do"**.
5. Nhấn **"Xác nhận"**.

> **Lưu ý:** Không trừ quá số điểm khách đang có. Hãy ghi lý do rõ ràng để sau này còn tra lại được.

> 📷 _\[Cần chụp màn hình: form Cộng/trừ điểm thủ công]_

## Hạng thành viên

Vào **Hạng thành viên** và nhấn **"Thêm hạng"**:

- **Tên hạng** — ví dụ `Bạc`, `Vàng`, `Kim cương`.
- **Mốc chi tiêu tối thiểu** — khách chi tới mức này thì lên hạng. Hạng thấp nhất để **0**. Hai hạng không được trùng mốc.
- **Màu badge**, **Huy hiệu**, **Mô tả** — phần hiển thị cho khách xem.
- **Mức giảm giá** — với từng dịch vụ, đặt mức ở dòng **"Mặc định (tất cả)"**, tính theo phần trăm hoặc số tiền cố định. Muốn một danh mục có mức khác thì thêm ở **"Chiết khấu theo danh mục"**; mức này được ưu tiên hơn mức mặc định.
- **Trạng thái** — chọn **Hoạt động**.

Nhấn **"Lưu thay đổi"** để hoàn tất.

> **Giá niêm yết trên website không đổi.** Khách được giảm khi **đặt dịch vụ**, nên đừng lo nếu trang sản phẩm vẫn hiện giá cũ. Sau khi cài xong, bạn nên đăng nhập bằng một tài khoản khách có hạng và đặt thử từng loại dịch vụ để chắc mức giảm đã đúng.

> 📷 _\[Cần chụp màn hình: form thêm hạng thành viên, thấy phần mức giảm theo dịch vụ]_

## Khách hàng theo hạng

Hệ thống **tự** lên hoặc xuống hạng theo tổng tiền các đơn đã thanh toán và hoàn thành. Bạn chỉ cần can thiệp trong hai trường hợp:

**Muốn xếp hạng đặc biệt cho một khách** (ví dụ khách VIP mới): nhấn **"Đổi hạng"**, chọn hạng, ghi chú rồi **"Lưu"**. Hạng này sẽ bị **khoá**: hệ thống không tự thay đổi nữa. Muốn trả về tự động, nhấn **"Bỏ khoá & xét lại theo chi tiêu"**.

**Vừa sửa mốc chi tiêu của các hạng:** nhấn **"Xét lại toàn bộ"** để hệ thống tính lại cho tất cả khách. Nếu có nhiều khách, việc này có thể mất vài phút.

> 📷 _\[Cần chụp màn hình: trang Khách hàng theo hạng]_

## Lưu ý & xử lý sự cố

**Khách đặt rồi mà không có điểm:** kiểm tra lần lượt: đơn đã **trả đủ tiền** chưa, khách có **đăng nhập** lúc đặt không, có phải tài khoản **đại lý** không, và tính năng có đang bật không. Nếu cần, bạn cộng tay cho khách và ghi lý do.

**Khách không dùng được hết điểm:** có thể đã chạm mức tối đa trên mỗi đơn, mặc định là 50% giá trị đơn, hoặc số điểm chưa đạt mức tối thiểu mỗi lần dùng.

**Khách mua nhiều từ trước mà hạng vẫn thấp:** hệ thống chỉ tính chi tiêu từ ngày ghi ở dòng **"Hạng tính chi tiêu từ"** trong phần cài đặt. Đơn trước ngày đó không được gộp. Với khách thân thiết, bạn có thể dùng **"Đổi hạng"**.

**Tắt tính năng thì điểm cũ có mất không?** Không. Điểm vẫn được giữ và khách vẫn xem được, chỉ là không cộng thêm và không dùng để trừ tiền được cho tới khi bật lại.

## Xem thêm

- [1.1. Mã giảm giá](ma-giam-gia.md) — một cách giảm giá khác, dùng cho mọi khách.
- [3.8. Booking](../khoi-san-pham/booking.md) — kiểm tra trạng thái thanh toán của đơn.
- [4.1. Người dùng](../khoi-he-thong/nguoi-dung.md) — quản lý tài khoản khách hàng.
- [4.12. Kho ứng dụng](../khoi-he-thong/kho-ung-dung.md) — bật hoặc tắt tính năng.
