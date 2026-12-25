# 3.21. Tiền về bất thường

Bình thường, khách chuyển tiền xong thì hệ thống tự ghi vào đúng đơn. Nhưng có lúc tiền đã về mà hệ thống **không biết ghi vào đâu**: khách ghi sai nội dung chuyển khoản, trả tiền cho một đơn đã huỷ, trả hai lần, trả thiếu…

Những khoản đó nằm lại ở mục này chờ bạn quyết định. Nếu không ai xem, khách đã trả tiền mà đơn vẫn báo chưa thanh toán, và người đầu tiên phát hiện sẽ là một khách đang bực mình.

> **Đường dẫn:** Menu bên trái > **Tiền về bất thường** (cùng nhóm với **Quản lý đơn hàng**)

> **Lưu ý:** Chỉ tài khoản **Quản trị viên** thấy mục này. Nhân viên thường không thấy là đúng, không phải lỗi.

> **Hãy tự mở mục này mỗi ngày.** Hệ thống **không gửi email** cho hầu hết các khoản ở đây. Bạn chỉ được báo ngay nếu đã bật [thông báo qua Telegram hoặc Discord](../khoi-he-thong/tich-hop/thong-bao-telegram-discord.md). Riêng loại "Đã thu tiền — CHƯA giao được dịch vụ" thì có gửi email cho quản trị.

> 📷 _\[Cần chụp màn hình: trang Tiền về bất thường, thấy các thẻ ở trên và vài dòng trong bảng]_

## Nguyên tắc quan trọng nhất

> **Cẩn thận:** Trước khi bấm bất cứ nút nào, hãy mở **sao kê ngân hàng** hoặc **trang quản trị của cổng thanh toán** để chắc chắn tiền đã thật sự về. Một dòng ở đây là lời báo cần kiểm tra, **chưa phải bằng chứng** là bạn đã nhận được tiền.

## Đọc màn hình

Các **thẻ ở phía trên** cho biết số khoản **Chờ xử lý**, số khoản **Chờ hoàn tiền** kèm tổng tiền, và số khoản theo từng loại. Nhấn vào thẻ để lọc.

Bạn cũng có thể lọc theo trạng thái, theo loại, hoặc gõ mã giao dịch, mã đơn, nội dung chuyển khoản vào ô tìm kiếm rồi nhấn **"Lọc"**. Nhấn **"Bỏ lọc"** để xem lại toàn bộ.

Trong bảng, ba cột đáng đọc nhất là **Nội dung CK** (khách đã ghi gì khi chuyển), **Đơn / ví** (hệ thống đoán khoản này của đơn nào) và **Ghi chú hệ thống** (vì sao không tự ghi được).

## Gặp loại nào thì làm gì?

| Loại trên màn hình | Chuyện gì đã xảy ra | Nên làm |
|---|---|---|
| Tiền về cho đơn ĐÃ HUỶ | Khách trả muộn, đơn đã bị huỷ | Còn chỗ thì khôi phục đơn; hết chỗ thì hoàn tiền |
| Tiền về cho đơn ĐÃ THANH TOÁN (trả trùng) | Khách trả hai lần | Hoàn lại khoản thừa |
| Tiền về cho đơn còn NHÁP | Khách trả tiền khi chưa điền xong thông tin | Gọi khách hoàn tất thông tin đặt chỗ, sau đó ghi nhận |
| Cổng báo ĐÃ TRẢ cho phiếu thanh toán đã huỷ / hỏng | Khách trả bằng phiếu cũ, đơn chưa được ghi nhận | Đối chiếu cổng rồi ghi nhận vào đơn |
| Số tiền THIẾU / THỪA so với đơn / phiếu | Khách chuyển lệch số tiền | Liên hệ khách để thu thêm hoặc hoàn phần thừa |
| Một lần chuyển ghi NHIỀU mã đơn | Khách gộp tiền nhiều đơn | Hỏi khách, rồi ghi nhận vào đúng đơn |
| Nội dung không khớp đơn / mã nạp ví nào | Khách quên ghi hoặc ghi sai mã đơn | Tìm đơn theo số tiền và tên người chuyển, rồi ghi nhận |
| Tiền nạp ví cho yêu cầu đã duyệt / từ chối | Đại lý chuyển tiền cho yêu cầu nạp cũ | Xử lý ở màn ví đại lý, hoặc lập phiếu hoàn |
| Cổng báo tiền về nhưng site đang TẮT cổng đó | Cổng thanh toán đang tắt trên website | Bật lại cổng. **Đừng ghi tay** (xem cảnh báo bên dưới) |
| Cổng báo tiền về nhưng sai / thiếu mã bí mật hoặc chữ ký | Cấu hình cổng bị sai, hoặc có người giả mạo | Kiểm tra cấu hình cổng. **Đừng ghi tay** |
| Tingee báo tiền vào tài khoản KHÁC tài khoản chuyển khoản của site | Tiền vẫn được ghi nhận bình thường, nhưng vào tài khoản khác | Kiểm tra tài khoản đang cài, rồi đóng kèm ghi chú |
| Lỗi khi xử lý báo tiền về | Hệ thống gặp trục trặc đúng lúc nhận tin | Cho cổng gửi lại tin báo, từ nhật ký trong trang quản trị của cổng |
| Đơn "đã thanh toán" qua cổng đang ở chế độ THỬ | Cổng đang chạy thử nên **không có tiền thật** | Tắt chế độ thử ngay, xem lại đơn trước khi giao dịch vụ |
| Đã thu tiền — CHƯA giao được dịch vụ | Khách đã trả nhưng vé, mã hoặc phòng chưa tới tay khách | **Làm ngay.** Giao lại ở màn của dịch vụ đó, hoặc hoàn tiền |

> **Cẩn thận với loại "TẮT cổng" và "sai mã bí mật":** sau khi bạn sửa xong, cổng có thể **tự gửi lại** tin báo, và hệ thống tự ghi tiền rồi tự đóng dòng này. Nếu trước đó bạn đã ghi tay, tiền có thể bị cộng **hai lần**.

## Cách 1: Ghi nhận tiền vào đơn

Dùng khi đã xác định đúng khoản tiền này thuộc đơn nào.

**Bước 1:** Ở cột **Xử lý**, mở **"Ghi nhận vào đơn"**. Với đơn đã huỷ, nút có tên **"Khôi phục đơn + ghi nhận tiền"**.

**Bước 2:** Nếu hệ thống chưa biết đơn nào, nhập mã vào ô **"Mã đơn nhận khoản này"**.

**Bước 3:** Với đơn đã huỷ, hệ thống sẽ kiểm tra còn chỗ không. Có dịch vụ hệ thống không tự kiểm tra được; khi đó bạn tự xác minh rồi tích **"Tôi đã kiểm còn chỗ"**.

**Bước 4:** Nhấn **"Ghi nhận"** và xác nhận.

> **Lưu ý:** Thao tác này thay đổi số tiền của đơn và **gửi email báo đã thanh toán** cho khách. Hãy chắc chắn đúng đơn trước khi bấm.

Có những trường hợp không ghi nhận được, khi đó hãy lập phiếu hoàn:

- Đơn đã huỷ mà dịch vụ **hết chỗ**.
- Đơn đã huỷ của vé máy bay, eSIM, vé vui chơi hoặc khách sạn lấy từ đối tác bên ngoài, vì chỗ do đối tác giữ.
- Đơn **đã đủ tiền** rồi, khoản này là tiền thừa.

## Cách 2: Hoàn tiền cho khách

> **Cẩn thận:** Hệ thống **không tự chuyển tiền**. Phiếu hoàn chỉ để ghi nhớ rằng bạn còn nợ khách khoản này. Bạn phải tự chuyển tiền rồi quay lại đánh dấu.

**Bước 1:** Mở **"Lập phiếu hoàn"**, nhập số tiền (không vượt quá khoản đã về).

**Bước 2:** Chọn kênh hoàn: **Chuyển khoản ngân hàng**, **Hoàn qua cổng thanh toán**, **Cộng vào ví khách (làm tay)** hoặc **Khác**.

**Bước 3:** Ghi số tài khoản nhận tiền hoặc lý do, rồi lưu. Khoản này chuyển sang **Chờ hoàn tiền**.

**Bước 4:** Tự chuyển tiền cho khách theo kênh đã chọn.

**Bước 5:** Quay lại, điền ô **"Mã giao dịch hoàn / cách đã hoàn"** rồi nhấn **"Đã hoàn tiền"**.

> 📷 _\[Cần chụp màn hình: cột Xử lý của một dòng, mở phần Lập phiếu hoàn]_

## Cách 3: Đóng kèm ghi chú

Dùng khi khoản này không cần ghi vào đơn cũng không cần hoàn, ví dụ bạn đã xử lý ở nơi khác.

1. Mở **"Đóng kèm ghi chú"**.
2. Viết rõ bạn đã làm gì (ít nhất 5 ký tự).
3. Nhấn **"Đóng khoản này"**.

> **Mẹo:** Hãy viết ghi chú đủ để ba tháng sau kế toán đọc vẫn hiểu. "Đã gọi khách, khách chuyển nhầm, đã trả lại tiền mặt ngày 5" tốt hơn nhiều so với "xong rồi".

## Lưu ý & xử lý sự cố

**Khách báo đã chuyển tiền mà đơn vẫn "Chưa thanh toán":** tìm ở đây theo mã đơn hoặc nội dung chuyển khoản. Nếu không có, hãy kiểm tra sao kê: có thể tiền chưa về, hoặc tài khoản ngân hàng đó không được nối tự động với website.

**Báo "Khoản này đã có người xử lý":** đồng nghiệp vừa bấm trước bạn. Tải lại trang để xem kết quả, đừng làm lại lần nữa.

**Báo "Hết chỗ — không khôi phục được":** chỗ đã bán cho người khác. Hãy gọi khách để đổi ngày, hoặc lập phiếu hoàn.

**Không thấy nút "Lập phiếu hoàn":** một số loại chưa chắc có tiền thật, hoặc tiền đã được ghi nhận bình thường, nên chỉ có thể đóng kèm ghi chú.

**Đơn đã bị xoá:** khôi phục đơn trước rồi mới ghi nhận được, hoặc lập phiếu hoàn.

**Cùng một loại xuất hiện liên tục:** đó thường là dấu hiệu cổng thanh toán cài sai, không phải lỗi của từng khách. Hãy báo đơn vị triển khai.

## Xem thêm

- [3.8. Booking](booking.md) — xem lại đơn sau khi ghi nhận tiền.
- [3.20. Yêu cầu huỷ đơn](yeu-cau-huy-don.md) — khi đại lý xin huỷ đơn đã trả tiền.
- [Thông báo Telegram / Discord](../khoi-he-thong/tich-hop/thong-bao-telegram-discord.md) — để được báo ngay khi có khoản bất thường.
- [Thanh toán Tingee](../khoi-he-thong/tich-hop/thanh-toan-tingee.md) — tự động ghi nhận chuyển khoản.
