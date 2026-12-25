# Hướng dẫn sử dụng tính năng AI

TourkitWeb có sẵn **trợ lý ảo AI** giúp tư vấn khách hàng tự động 24/7, kể cả lúc bạn đang ngủ hoặc ngoài giờ làm việc.

Hiểu đơn giản: AI đóng vai một nhân viên tư vấn không bao giờ nghỉ. Khách vào website hỏi "tôi muốn đi Đà Nẵng 3 ngày cho 4 người", AI sẽ tự lên lịch trình và gợi ý đúng những tour bạn đang bán.

## Hệ thống có 2 công cụ AI

| Công cụ | Khách dùng để làm gì |
|---|---|
| **Trip Planner AI** | Tự lên lịch trình chi tiết theo điểm đến, ngày đi, sở thích |
| **Chat Bot AI** | Hỏi đáp trực tiếp qua khung chat ở góc màn hình |

Cả hai đều lấy dữ liệu **từ chính kho tour/khách sạn của bạn**, nên gợi ý đưa ra là sản phẩm bạn đang bán thật, không phải thông tin chung chung trên mạng.

## Tài liệu này chia làm 2 phần

Bạn hãy đọc phần phù hợp với vai trò của mình:

- **[Tính năng AI cho Enduser](ai-cho-enduser.md)** — dành cho **khách hàng** của bạn. Mô tả những gì khách nhìn thấy và thao tác trên website. Bạn nên đọc phần này trước để hiểu khách đang trải nghiệm điều gì.

- **[Tính năng AI cho Admin](ai-cho-admin.md)** — dành cho **bạn, người quản trị**. Hướng dẫn nạp dữ liệu vào AI, chỉnh giao diện khung chat, thiết lập tính cách trợ lý ảo, và theo dõi hạn mức sử dụng.

## Thứ tự nên làm nếu bạn mới bắt đầu

Công cụ AI hiện có hai thế hệ. Trước tiên hãy xem website bạn dùng bản nào ở đầu trang [Tính năng AI cho Admin](ai-cho-admin.md).

**Bản mới** — trợ lý đọc thẳng sản phẩm đang bán trên website, không phải nạp dữ liệu:

1. Đăng đầy đủ sản phẩm và nhớ bấm **"Xuất bản"**.
2. Khai khoá AI và bật trợ lý theo bài [4.10.8. OpenAI](../khoi-he-thong/tich-hop/openai.md).
3. Điền thông tin công ty để trợ lý trả lời đúng chính sách của bạn.
4. Tự vào website hỏi thử vài câu như một khách hàng thật.

**Bản cũ** — trợ lý **không tự biết** bạn bán gì. Bạn phải nạp dữ liệu trước, nếu không trợ lý sẽ trả lời trống rỗng hoặc sai:

1. Đăng đầy đủ tour/khách sạn của bạn và nhớ bấm **"Xuất bản"**.
2. Vào phần [Tính năng AI cho Admin](ai-cho-admin.md) → **Nạp dữ liệu** vào AI.
3. Chỉnh **giao diện khung chat** cho hợp màu thương hiệu của bạn.
4. Thiết lập **System Prompt** để quy định cách trợ lý ảo xưng hô và tư vấn.
5. Tự vào website thử hỏi vài câu như một khách hàng thật để kiểm tra.

> **Lưu ý quan trọng (chỉ với bản cũ):** Mỗi khi bạn thêm tour mới hoặc sửa giá, hãy **nạp lại dữ liệu** cho AI. Nếu không, trợ lý ảo vẫn tư vấn theo thông tin cũ và có thể báo sai giá cho khách.

> **Lưu ý:** Tính năng AI có thể chưa được bật trên website của bạn, hoặc bị giới hạn số lượt sử dụng theo gói dịch vụ. Nếu không thấy, hãy liên hệ đơn vị triển khai.
