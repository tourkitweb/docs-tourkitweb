# 4.10.8. OpenAI

Trang này gom **ba việc khác nhau** liên quan tới AI. Chúng nằm chung một chỗ nên rất dễ nhầm, hãy xem bạn cần cái nào:

| Phần trên trang | Để làm gì | Ai dùng |
| --- | --- | --- |
| **API Key** và **Model Name** | AI viết nội dung giúp bạn (nút **Magic Text**) | Nhân viên soạn bài |
| **API cho chatbot** | Cho trợ lý chat đọc tour, khách sạn, giá của website | Hệ thống |
| **Trợ lý tư vấn trên website** | Khung chat trả lời khách | Khách hàng |

> **Đường dẫn:** Menu bên trái > **Tích hợp** > **OpenAI**

> **Lưu ý:** Tính năng AI có thể chưa được bật trên website của bạn. Nếu không thấy mục này, hãy liên hệ đơn vị triển khai.

> 📷 _\[Cần chụp màn hình: trang Tích hợp > OpenAI, phần trên cùng — che các khoá]_

## a, AI viết nội dung (Magic Text)

Khi soạn tour, khách sạn, tin tức, bạn có thể gõ vài từ khoá để AI viết nháp giúp. Muốn dùng, website cần một tài khoản OpenAI trả phí.

1. Dán khoá của OpenAI vào ô **API Key**. Dưới ô có liên kết hướng dẫn cách lấy.
2. Điền tên mô hình vào ô **Model Name**, ví dụ `gpt-4o-mini`.
3. Bấm nút lưu màu xanh lá ở góc trên bên phải.

Để trống hai ô thì website dùng cấu hình có sẵn trên máy chủ, nếu đơn vị triển khai đã khai.

> **OpenAI tính tiền theo lượng chữ AI viết**, trừ vào tài khoản của người giữ khoá. Chỉ nên cấp quyền này cho người thật sự soạn bài.

> **Đọc lại trước khi đăng.** AI có thể bịa giá, giờ bay, tên địa danh. Bản AI viết chỉ là bản nháp.

## b, API cho chatbot

Đây là "cánh cửa" để trợ lý chat đọc được danh sách dịch vụ, giá và lịch của website. Cửa đóng thì trợ lý không biết bạn đang bán gì.

1. Tích **"Mở API cho chatbot bên ngoài đọc danh sách dịch vụ, giá, lịch"**.
2. Điền **Khoá API chatbot**. Bên dưới ô có gợi ý sẵn một khoá ngẫu nhiên, bạn copy dùng luôn được.
3. Bấm lưu.
4. Bấm **"Test tất cả API"** để kiểm tra. Mọi dòng có dấu ✓ là ổn.

> **Đổi khoá là phải báo đơn vị triển khai.** Bên trợ lý chat vẫn giữ khoá cũ thì sẽ bị từ chối và ngừng tư vấn được.

> **Không dùng chatbot thì để tắt.** Không có lý do gì để mở cửa khi không ai cần vào.

## c, Trợ lý tư vấn trên website

Khung chat ở góc màn hình, tự trả lời khách về tour, khách sạn, vé đang bán. Khách muốn gặp người thật thì để lại số điện thoại ngay trong khung chat.

**Cần đủ ba điều kiện thì khung chat mới hiện:**

1. Đơn vị triển khai đã nối website với dịch vụ trợ lý.
2. **API cho chatbot** ở phần b đang bật và có khoá.
3. Ô **"Hiện khung chat"** được tích.

Thiếu điều kiện nào, trang này hiện dòng nhắc màu vàng.

Cách điền từng ô (lời chào, nút chọn nhanh, màu, ngôn ngữ, thông tin thêm cho trợ lý) xem ở bài [Tính năng AI cho Admin](../../tinh-nang-ai/ai-cho-admin.md#tro-ly-tu-van-tren-website-ban-moi).

> 📷 _\[Cần chụp màn hình: khung "Trợ lý tư vấn trên website" trong trang Tích hợp > OpenAI]_

## Lưu ý & xử lý sự cố

**Bấm Magic Text báo "Chưa cấu hình khoá AI".** Ô API Key hoặc Model Name đang trống. Điền đủ cả hai rồi lưu.

**Nhân viên bấm Magic Text bị báo không có quyền.** Quyền này phải cấp riêng. Vào **Người dùng** > **Quản lý vai trò**, tích quyền dùng AI viết nội dung cho vai trò của họ.

**Đã bật khung chat mà không thấy trên website.** Xem dòng nhắc màu vàng hoặc xanh trên trang này. Hay gặp nhất: API cho chatbot chưa có khoá, hoặc website còn gắn chatbot cũ. Khi còn chatbot cũ, khung chat mới **tự ẩn** để khách không thấy hai nút chồng nhau.

**"Test tất cả API" có dòng ✗.** Chụp lại bảng kết quả gửi đơn vị triển khai.

## Xem thêm

* [Tính năng AI cho Admin](../../tinh-nang-ai/ai-cho-admin.md) — thiết lập trợ lý và khối lên lịch trình
* [Tính năng AI cho Enduser](../../tinh-nang-ai/ai-cho-enduser.md) — khách nhìn thấy gì
* [4.10. Tích hợp](../tich-hop.md)
