# Nhập bảng giá phòng từ Excel

Mỗi năm khách sạn thường có một bảng giá hợp đồng chia theo mùa: mùa thấp, mùa cao, cuối tuần, lễ Tết. Nhập từng khoảng ngày cho từng phòng vào lịch **"Giá & phòng trống"** thì rất lâu và dễ sót. Tính năng **Nhập bảng giá từ Excel** cho bạn điền cả bảng giá của **một khách sạn** vào một file Excel rồi tải lên một lần.

Hệ thống kiểm tra từng dòng và cho bạn **xem trước** kết quả. Chỉ khi bạn bấm **"Ghi lên web"** thì giá trên website mới thay đổi.

Một file làm được ba việc:

* **Giá từng đêm** của từng phòng, theo khoảng ngày và theo thứ trong tuần, kèm số phòng mở bán.
* **Gói ăn** khách chọn thêm (ăn trưa, ăn tối…).
* **Phụ thu** khi thêm người lớn hoặc trẻ em.

> **Khác bài "Nhập hàng loạt bằng Excel" thế nào?** Bài [Nhập hàng loạt bằng Excel](import-excel.md) dùng để **tạo** khách sạn và phòng mới. Bài này chỉ **đặt giá theo ngày** cho các phòng **đã có** của một khách sạn. Hai loại file mẫu khác nhau, không dùng lẫn được.

## Trước khi bắt đầu

Kiểm tra nhanh ba điều. Thiếu điều nào thì file sẽ báo lỗi:

1. **Khách sạn đã có đủ các loại phòng**, và phòng đã đặt tên. File mẫu chỉ có những phòng đang có, phòng chưa tạo thì không nhập giá được. Xem [Nhập & quản lý phòng](phong.md).
2. **"Số lượng phòng" ở form phòng đúng với thực tế.** Số phòng mở bán ghi trong file không được lớn hơn con số này.
3. **Máy có phần mềm mở được file Excel (.xlsx)**, ví dụ Microsoft Excel.

## Mở màn nhập bảng giá

1. Vào khu nhà cung cấp, mở mục **Hotel** (danh sách khách sạn).
2. Ở thẻ khách sạn cần nhập giá, bấm **"Danh sách phòng"**.
3. Ở đầu màn danh sách phòng, bấm **"Giá & phòng trống"**.
4. Ngay dưới tiêu đề _"Giá & phòng trống: tên khách sạn"_ có một dòng link: _Quản lý phòng · … · Nhập bảng giá từ Excel_. Bấm **"Nhập bảng giá từ Excel"**.

> 📷 _\[Cần chụp màn hình: đầu màn "Giá & phòng trống" của một khách sạn, thấy dòng link "Quản lý phòng · Nhập bảng giá từ Excel" ngay dưới tiêu đề]_

> **Không thấy link "Nhập bảng giá từ Excel"?** Khách sạn này thuộc một trong các trường hợp không nhập được bằng file. Xem mục **"Khi nào không dùng được"** ở cuối bài.

Màn nhập bảng giá có ba ô xếp theo thứ tự: **1. Tải file mẫu → 2. Điền giá → 3. Tải lên và xem trước**. Ở đầu màn luôn có link **"Lịch giá & phòng trống"** để quay lại lịch.

> 📷 _\[Cần chụp màn hình: màn "Nhập bảng giá từ Excel" với ba ô 1. Tải file mẫu, 2. Điền giá, 3. Tải lên và xem trước]_

## Bước 1: Tải file mẫu

Bấm nút **"Tải file mẫu (.xlsx)"**. Máy tải về một file có tên dạng `Bang-gia-ten-khach-san-2026-12-13.xlsx`.

File mẫu được làm **riêng cho từng khách sạn**, ngay lúc bạn bấm tải:

* Đã có sẵn **tên tất cả các phòng** của khách sạn trong ô chọn thả xuống.
* Đã điền sẵn **gói ăn và phụ thu đang dùng** trên web. Không sửa gì ở hai phần này thì khi tải lên, gói ăn và phụ thu vẫn giữ như cũ.

> **Mỗi khách sạn một file.** Tải file của khách sạn A lên màn của khách sạn B sẽ bị từ chối, kèm câu báo _"File này là mẫu của khách sạn … không phải …"_. Việc này để tránh ghi nhầm giá sang khách sạn khác.

> **Mới thêm phòng thì tải lại file mẫu.** File tải từ trước sẽ không có phòng mới trong danh sách thả xuống.

## Bước 2: Điền giá vào file

Mở file ra. Ở đáy bảng tính có các thẻ, mỗi thẻ là một trang:

| Trang | Dùng để |
|---|---|
| **HƯỚNG DẪN** | Giải thích từng cột, có bảng ví dụ dùng tên phòng thật của khách sạn bạn. Nên đọc một lần. |
| **GIÁ PHÒNG** | Bắt buộc. Giá từng phòng theo khoảng ngày. |
| **GÓI ĂN** | Không bắt buộc. Các gói khách chọn thêm. |
| **PHỤ THU** | Không bắt buộc. Phụ thu khi thêm người. |

Quy tắc chung cho cả ba trang:

* **Chỉ điền vào ô nền vàng nhạt.** Cột có dấu **(\*)** là bắt buộc.
* **Không đổi chữ ở dòng tiêu đề** (dòng nền xanh đậm). Hệ thống nhận ra từng cột nhờ tên tiêu đề, nên đổi tên thì cột đó bị coi như không có.
* **Ở cột "Phòng", luôn chọn trong danh sách thả xuống**, đừng gõ tay. Số trong ngoặc như `(#125)` là mã của phòng trên web, giữ nguyên số này.
* File còn một trang ẩn tên **DANH MỤC**, chứa dữ liệu hệ thống dùng để đối chiếu. **Không mở, không sửa** trang này.

### Trang GIÁ PHÒNG

Mỗi dòng là giá của **một phòng trong một khoảng ngày**. File đã điền sẵn **mỗi phòng một dòng**, mới có tên phòng. Phòng có nhiều mùa giá thì **chép dòng đó xuống** thành nhiều dòng, mỗi dòng một mùa. Dòng chỉ có tên phòng mà chưa có ngày, chưa có giá sẽ được bỏ qua.

| Cột | Cách điền |
|---|---|
| **Phòng (\*)** | Chọn trong danh sách thả xuống. |
| **Từ ngày (\*)** | Đêm đầu tiên áp giá. Gõ ngày/tháng/năm — **ngày trước, tháng sau** — ví dụ `05/02/2027` là ngày 5 tháng 2. Máy tính đặt kiểu ngày nào cũng hiểu đúng, miễn là gõ tay vào ô của file mẫu. |
| **Đến ngày (\*)** | **Đêm cuối cùng** áp giá, **tính cả đêm đó**. Ví dụ ghi `30/04/2027` thì khách ngủ đêm 30/04 (trả phòng sáng 01/05) vẫn được tính giá của dòng này. |
| **Áp dụng thứ** | Để trống = mọi ngày trong tuần. Hoặc chọn/ghi `T2-T5`, `T2-T6`, `T6-T7`, `T7-CN`, `CN-T5`…, hoặc liệt kê `T6, T7`. |
| **Giá bán lẻ (\*)** | Giá bán cho khách trên web, **mỗi phòng mỗi đêm**, ghi đủ số đồng: `1250000`, `1.250.000` hay `1,250,000` đều được. Ghi `0` thì những đêm đó hiện **"Liên hệ"**. |
| **Số phòng mở bán** | Số phòng bán cho những đêm đó. **Để trống = giữ nguyên** số đang mở bán trên web. |
| **Ghi chú** | Để bạn tự ghi nhớ, ví dụ "Mùa cao". Hệ thống không đọc cột này. |

> **"Thứ" là ĐÊM khách ngủ lại**, không phải ngày nhận phòng hay trả phòng. Giá "cuối tuần" của khách sạn thường là đêm thứ 6 và đêm thứ 7, nên ghi `T6-T7`. **Đừng ghi chữ "cuối tuần"**: nơi thì hiểu là T6–T7, nơi thì hiểu là T7–CN, nên hệ thống báo lỗi chứ không đoán.

> **Ghi giá thế nào?** Gõ đủ số đồng theo kiểu nào cũng được: `1250000`, `1.250.000` hoặc `1,250,000`, thêm chữ "đ" ở cuối cũng được. Áp dụng cho mọi ô tiền trong file (giá, gói ăn, phụ thu). **Không ghi tắt** kiểu `1,25tr` hay `1.5`. Giá phòng dưới 10.000đ (mà khác 0) bị coi là ghi tắt và báo lỗi, để không bán nhầm phòng giá 1.500đ. Ô tiền **không tính công thức** (`=E3+200000`), hãy gõ thẳng số tiền.

**Ví dụ:** phòng Deluxe có giá mùa thấp khác nhau giữa đêm thường và đêm cuối tuần, cộng thêm giá Tết riêng:

| Phòng | Từ ngày | Đến ngày | Áp dụng thứ | Giá bán lẻ | Ghi chú |
|---|---|---|---|---|---|
| Deluxe (#125) | 01/01/2027 | 30/04/2027 | T2-T5 | 1.500.000 | Mùa thấp, đêm thứ 2 – thứ 5 |
| Deluxe (#125) | 01/01/2027 | 30/04/2027 | T6-CN | 1.800.000 | Mùa thấp, đêm thứ 6 – chủ nhật |
| Deluxe (#125) | 05/02/2027 | 11/02/2027 |  | 2.500.000 | Tết |

Các đêm từ 05/02 đến 11/02 nằm trong cả dòng Tết lẫn hai dòng mùa thấp. Hệ thống dùng giá Tết, theo luật ở mục ngay dưới.

> 📷 _\[Cần chụp màn hình: trang GIÁ PHÒNG trong Excel đã điền vài dòng như ví dụ, đang mở ô chọn thả xuống ở cột Phòng]_

#### Hai dòng cùng phủ một đêm: dòng nào được dùng?

Với cùng một phòng, nếu một đêm nằm trong nhiều dòng thì **dòng có ít đêm hơn được dùng**. Dòng Tết 7 đêm thắng dòng mùa thấp vài chục đêm. Thứ tự các dòng trong file không quan trọng, bạn sắp xếp thế nào cũng ra cùng một kết quả.

Nếu hai dòng có **số đêm bằng nhau mà giá khác nhau**, hệ thống không đoán mà **báo lỗi** để bạn sửa.

> **Mẹo:** giá lễ Tết, giá sự kiện… luôn ghi thành **dòng riêng, khoảng ngày ngắn**. Ở màn xem trước, cột **"Đêm dùng"** cho biết mỗi dòng thực sự được dùng bao nhiêu đêm. Nhờ đó bạn kiểm được dòng nào đè lên dòng nào.

#### Những đêm không có giá

Hệ thống tính **khoảng bảng giá của từng phòng**: từ ngày đầu tiên tới ngày cuối cùng có trong các dòng của phòng đó.

* **Đêm nằm trong khoảng mà không dòng nào phủ** (ví dụ bạn quên một tuần giữa hai mùa) sẽ hiện **"Liên hệ"**. Khách không đặt trực tuyến được đêm đó. Màn xem trước sẽ liệt kê rõ những ngày này.
* **Đêm sau ngày cuối cùng**: tuỳ lựa chọn của bạn lúc tải lên (xem Bước 3).
* **Đêm trước ngày đầu tiên** và **đêm đã qua**: không thay đổi gì. Dòng có cả khoảng ngày đã qua được bỏ qua.

### Trang GÓI ĂN (không bắt buộc)

Gói ăn là phần khách **chọn thêm** khi đặt phòng, ví dụ ăn trưa, ăn tối, trọn gói. Giá gói được **cộng vào giá phòng, mỗi phòng mỗi đêm**.

| Cột | Cách điền |
|---|---|
| **Phòng (\*)** | Chọn phòng, hoặc chọn **"Tất cả phòng"** để áp cho mọi phòng. |
| **Tên gói (\*)** | Tên khách nhìn thấy, ví dụ "Ăn sáng + ăn tối". Tối đa 120 chữ. |
| **Giá cộng thêm (\*)** | Số tiền cộng thêm mỗi phòng mỗi đêm. Ghi `0` cho bữa **đã gồm trong giá phòng**, ví dụ "Ăn sáng" giá 0. |

Cần nhớ bốn luật:

* **Phòng có dòng ở trang này thì danh sách gói của phòng được THAY bằng đúng các dòng này.** Gói cũ không có trong file sẽ mất. Phòng **không có dòng nào** thì giữ nguyên gói như trên web.
* Nếu có cả dòng "Tất cả phòng" lẫn dòng riêng của một phòng, **cùng tên gói**, thì phòng đó dùng giá ở dòng riêng.
* Phòng có gói mà **không gói nào giá 0** thì hệ thống tự thêm một dòng **"Giá phòng (không chọn thêm)"** giá 0, để khách vẫn chọn đặt riêng phòng được.
* Muốn **tắt hết gói** của một phòng, ghi tên gói là **"Không có gói"**. Xoá hết các dòng của phòng đó **không** tắt được gói, vì phòng không có dòng nào thì được giữ nguyên.

### Trang PHỤ THU (không bắt buộc)

Phụ thu khi phòng có thêm người, tính **mỗi người mỗi đêm**. File đã điền sẵn mức đang dùng trên web.

| Cột | Cách điền |
|---|---|
| **Phòng (\*)** | Chọn phòng, hoặc **"Tất cả phòng"**. |
| **Phụ thu người lớn thêm** | Số tiền cho mỗi người lớn thêm, mỗi đêm. |
| **Phụ thu trẻ em** | Số tiền cho mỗi trẻ em, mỗi đêm. |

* **Ô để trống = giữ nguyên** mức đang có. Ghi `0` = không thu nữa.
* Ghi một số lớn hơn 0 thì phụ thu của phòng được **bật**.
* **Số khách tối đa của phòng không sửa ở file này** mà ở form phòng. Phòng chưa cho thêm người lớn (người lớn tối đa bằng tiêu chuẩn) thì phụ thu người lớn chưa có tác dụng, màn xem trước sẽ nhắc bạn.
* Khách sạn đang tính tiền trẻ em **theo bảng độ tuổi** thì cột phụ thu trẻ em không được dùng, màn xem trước cũng sẽ nhắc.

## Bước 3: Tải lên và xem trước

Quay lại màn nhập bảng giá, ở ô **3. Tải lên và xem trước**:

1. Bấm vào ô **"Chọn file Excel đã điền"** và chọn file. Chỉ nhận file **.xlsx** hoặc **.xls**, tối đa **10MB**.
2. Chọn cách xử lý ở mục **"Sau ngày cuối cùng trong file"**:
   * **Hiện "Liên hệ"** (mặc định, khuyên dùng): các đêm sau ngày cuối của mỗi phòng hiện "Liên hệ", tới hết ngày 31/12 của năm kế tiếp. Mục đích là để web **không tự bán bằng giá của hợp đồng cũ** khi chưa có hợp đồng mới.
   * **Giữ nguyên giá đang có trên web**: không đụng tới các đêm sau ngày cuối.
3. Bấm **"Xem trước"**. Nút đổi thành "Đang đọc file…", bạn đợi vài giây.

Ví dụ: dòng cuối của phòng Deluxe kết thúc ngày 31/12/2027. Chọn "Hiện Liên hệ" thì từ đêm 01/01/2028 tới đêm 31/12/2028, phòng Deluxe hiện "Liên hệ".

> **Bước xem trước CHƯA ghi gì lên web.** Bạn có thể tải lên, xem, sửa file rồi tải lại bao nhiêu lần tuỳ ý.

### Đọc màn xem trước

> 📷 _\[Cần chụp màn hình: màn xem trước không có lỗi — sáu ô số, thẻ một phòng có bảng các dòng và cột "Đêm dùng", thanh "Ghi lên web" ở cuối]_

Từ trên xuống dưới, màn xem trước có:

1. **Dòng thông tin**: tên file vừa tải, cách xử lý sau ngày cuối, và câu nhắc _"Web chưa thay đổi gì cho tới khi bấm 'Ghi lên web'"_.
2. **Sáu ô số**:
   * **phòng có giá mới** và **đêm có giá**;
   * **đêm hở ⇒ "Liên hệ"**: các đêm bị bỏ sót giữa các dòng;
   * **đêm sau ngày cuối ⇒ "Liên hệ"**;
   * **lỗi phải sửa** (màu đỏ): khác 0 là **chưa ghi được**;
   * **chỗ nên kiểm lại** (màu vàng): vẫn ghi được, nhưng nên đọc qua.
3. **Khung đỏ "Có … lỗi"**: liệt kê từng lỗi kèm vị trí, ví dụ _GIÁ PHÒNG · dòng 7_. **"Dòng 7" đúng là dòng số 7 trong Excel** (số ở cột ngoài cùng bên trái bảng tính). Ngay dưới có ô **"Tải lên file đã sửa"** để bạn tải lại sau khi sửa, không phải quay về đầu.
4. **Khung vàng "Nên kiểm lại (vẫn ghi được)"**: ví dụ một giá lệch hẳn so với các dòng khác của phòng (có thể gõ thừa hoặc thiếu một số 0), hoặc đêm đang có giá sắp chuyển thành "Liên hệ".
5. **"Ghi chú (…)"**: bấm để mở. Đây là những điều bình thường để bạn biết, như dòng nào đè dòng nào, dòng nào đã qua nên được bỏ qua.
6. **Giá "từ" của khách sạn**, tức giá thấp nhất hiện ở danh sách khách sạn: giá cũ → giá mới.
7. **Mỗi phòng một thẻ**:
   * Đầu thẻ: tên phòng, khoảng bảng giá, giá thấp nhất – cao nhất.
   * Bảng các dòng của phòng: Dòng · Từ ngày · Đến ngày · Thứ · Giá bán lẻ · Số phòng · **Đêm dùng**. "Đêm dùng" ghi `5/7` nghĩa là dòng có 7 đêm, được dùng 5 đêm (2 đêm bị dòng ngắn hơn đè). Dòng **chữ mờ** là dòng không được dùng đêm nào. Dòng **gạch ngang** là dòng đã qua.
   * Gói ăn và phụ thu mới, kèm dòng chữ nhỏ **"Đang có: …"** để bạn so với hiện tại.

> **Hãy đọc lại cột ngày ở bảng của từng phòng.** Thấy ngày bị đảo (ghi 05/02 mà bảng hiện 02/05) thì xem mục xử lý sự cố về ngày tháng ở cuối bài.

> 📷 _\[Cần chụp màn hình: màn xem trước có lỗi — khung đỏ "Có … lỗi" với vài dòng "GIÁ PHÒNG · dòng …" và ô "Tải lên file đã sửa" ngay dưới]_

### Các lỗi hay gặp và cách sửa

| Câu báo (rút gọn) | Nguyên nhân và cách sửa |
|---|---|
| "Từ ngày" / "Đến ngày" **không đọc được** | Ngày ghi sai dạng. Ghi `01/01/2027`. |
| "Từ ngày" … **sau** "Đến ngày" … | Hai ngày bị đảo chỗ. |
| "Áp dụng thứ" **không hiểu** | Ghi kiểu `T2-T6`, `T6-T7`, `T6, T7`. Không ghi "cuối tuần", "ngày thường". |
| … **quá nhỏ** — ghi đủ số đồng | Giá bị ghi tắt (`1.5`, `1500`). Ghi `1500000`. |
| … **không phải số tiền** | Ô giá có chữ hoặc dấu lạ, ví dụ `1,5` hay `1tr`. Ghi đủ số đồng, ví dụ `1.500.000`. |
| … **là công thức** | Ô giá có công thức (`=…`). Ô tiền của file mẫu không tính công thức, hãy gõ thẳng số tiền. |
| **Thiếu "Giá bán lẻ"** | Dòng có ngày mà chưa có giá. Ghi giá, hoặc ghi `0` nếu muốn hiện "Liên hệ". |
| **Không có phòng "…"** ở khách sạn này | Tên phòng gõ tay bị sai, hoặc phòng đã bị xoá. Chọn lại trong danh sách thả xuống. Phòng mới thì tạo ở **Quản lý phòng** trước, rồi tải file mẫu mới. |
| Số phòng mở bán … **lớn hơn số phòng** của hạng này | Sửa "Số lượng phòng" ở form phòng trước, hoặc giảm số trong file. |
| Dòng … và dòng … **cùng độ dài** … nhưng **khác giá** | Hai dòng chồng nhau và có cùng số đêm. Sửa ngày hoặc thứ cho khỏi chồng. |
| **Không có đêm nào** từ … tới … đúng thứ … | Khoảng ngày quá ngắn so với thứ đã chọn, ví dụ 01/03 – 02/03 mà chọn `T7`. |
| "Đến ngày" **xa quá** | Chỉ nhập được giá trong khoảng 3 năm tới. |
| File này là **mẫu của khách sạn khác** | Tải file mẫu ở đúng màn của khách sạn này. |
| Trang … **thiếu cột bắt buộc** | Dòng tiêu đề bị đổi chữ hoặc bị xoá cột. Tải file mẫu mới rồi chép dữ liệu sang. |
| Trang GIÁ PHÒNG **quá 3000 dòng** | Chia thành nhiều file, tải lên lần lượt. |
| File **chưa có dòng giá nào** | Mới có tên phòng, chưa điền ngày và giá. |

## Bước 4: Ghi lên web

Khi không còn lỗi, cuối màn xem trước có thanh _"Đã xem kỹ? Bấm 'Ghi lên web' để cập nhật … phòng."_ với hai nút:

* **"Ghi lên web"**: ghi toàn bộ bảng giá. Nút đổi thành "Đang ghi…". **Đừng đóng trang hay bấm lại** cho tới khi xong.
* **"Huỷ"**: quay về, không thay đổi gì.

Ghi xong, màn hiện khung xanh, ví dụ _"Đã ghi bảng giá: 4 phòng, 2.193 đêm. 2 phòng cập nhật gói ăn."_ Khung có link **"Lịch giá & phòng trống"** và **"trang khách sạn"** để bạn kiểm lại.

> **Ghi là "tất cả hoặc không".** Nếu có trục trặc giữa chừng, hệ thống không ghi nửa vời: hoặc cả bảng giá được ghi, hoặc không có gì thay đổi.

> 📷 _\[Cần chụp màn hình: khung xanh "Đã ghi bảng giá: … phòng, … đêm" ở đầu màn nhập bảng giá, có link Lịch giá & phòng trống]_

### Cái gì thay đổi, cái gì giữ nguyên?

| Thay đổi theo file | Giữ nguyên |
|---|---|
| Giá từng đêm của các phòng có trong file | Đêm đã qua, và đêm trước ngày đầu tiên của mỗi phòng |
| Số phòng mở bán (chỉ những dòng có điền) | Phòng không có dòng nào trong file |
| Gói ăn, phụ thu (chỉ phòng có dòng ở hai trang này) | Đêm đang **đóng bán** vẫn đóng, muốn mở lại thì làm ở lịch "Giá & phòng trống" |
| Giá "từ" của khách sạn | Tên, mô tả, ảnh, số khách tối đa của phòng |

> **Phòng đang để giá gốc 0** ở form phòng (mọi ngày hiện "Liên hệ"): hệ thống tự nâng giá gốc lên bằng **giá thấp nhất trong file**, để những đêm có giá trong file bán được. Những đêm không có trong file vẫn giữ "Liên hệ" như trước.

> **Website có bán cho đại lý:** nếu quản trị viên đã đặt giá riêng cho đại lý ở những đêm bạn vừa ghi lại, giá riêng đó bị bỏ vì giá bán đã đổi. Có thoả thuận giá đại lý riêng thì báo quản trị viên đặt lại.

## Cập nhật giá lần sau

**Hãy giữ lại file Excel đã điền, đó là "bản gốc" của bạn.** File mẫu tải mới **không chứa** giá đang có trên web, chỉ có tên phòng, gói ăn và phụ thu. Lần sau cần sửa giá, bạn mở lại file cũ của mình, sửa rồi tải lên.

Khi tải lên lại:

* Đêm nào có trong file thì **ghi đè** giá trên web, kể cả giá bạn đã sửa tay ở lịch.
* Đêm bạn sửa tay ở lịch mà nằm ngoài file thì giữ nguyên, trừ khi đêm đó rơi vào phần "sau ngày cuối" và bạn chọn "Hiện Liên hệ".

### Chỉ sửa một đợt giá (khuyến mãi, lễ)

Nếu file mới **chỉ có vài dòng** cho một đợt ngắn, hãy chọn **"Giữ nguyên giá đang có trên web"** khi tải lên.

> **Cẩn thận:** file chỉ có một dòng khuyến mãi tháng 3 mà để mặc định "Hiện Liên hệ" thì **mọi đêm sau đợt khuyến mãi** của phòng đó (tới 31/12 năm sau) sẽ thành "Liên hệ", tức là ngừng bán. Màn xem trước sẽ cảnh báo trong khung vàng: _"… đêm đang có giá trên web sẽ chuyển thành 'Liên hệ'"_. Thấy câu này mà bạn không chủ ý thì bấm **"Huỷ"**, tải lên lại và chọn "Giữ nguyên giá đang có trên web".

## Khi nào không dùng được

Với các khách sạn dưới đây, link "Nhập bảng giá từ Excel" bị ẩn. Nếu vẫn mở được màn nhập, bạn chỉ thấy một câu báo thay cho ba ô:

| Câu báo | Lý do | Bạn làm gì |
|---|---|---|
| _"Khách sạn này lấy phòng và giá trực tiếp từ đối tác…"_ | Giá do hệ thống đối tác gửi sang, không nhập tay. | Không cần nhập. |
| _"Khách sạn đang bán theo loại giá…"_ | Website đang bán theo **Loại giá**: giá nằm ở từng loại giá, không nằm ở lịch phòng. | Nhập giá ở màn **Loại giá**. |
| _"Khách sạn chưa có phòng…"_ | Chưa có phòng nào để đặt giá. | Thêm phòng ở **Quản lý phòng** trước. |

## Lưu ý & xử lý sự cố

**Màn xem trước hiện ngày bị đảo ngày và tháng (ghi 05/02 mà bảng hiện 02/05):** thường do ngày được **dán từ một file Excel khác**, hoặc ô ngày đã bị đổi định dạng. Máy tính để kiểu ngày tháng của Mỹ (tháng trước, ngày sau) sẽ hiểu sai những ngày đó. Cách sửa: gõ lại ngày **bằng tay** vào ô của file mẫu, dạng `05/02/2027`. Vẫn sai thì tải file mẫu mới rồi gõ lại phần ngày.

**Muốn dùng công thức để tính giá** (ví dụ giá cuối tuần = giá thường + 200.000): ô tiền của file mẫu không tính công thức. Tính ở một file Excel khác, rồi chép kết quả sang bằng chuột phải → **Dán đặc biệt / Paste Special** → **Giá trị / Values**. Hoặc gõ thẳng số.

**Phòng mới không có trong danh sách thả xuống:** file mẫu được tải về từ trước khi bạn thêm phòng. Tải file mẫu mới rồi chép các dòng giá sang.

**Bấm "Ghi lên web" thì báo "File đã hết hạn hoặc không còn — vui lòng tải lên lại.":** bạn để màn xem trước quá lâu (file tải lên chỉ được giữ tối đa khoảng một ngày), hoặc file này đã được ghi xong rồi. Tải file lên và xem trước lại.

**Báo "Không đọc được file" hoặc "File phải là định dạng .xlsx hoặc .xls":** file không phải Excel, hoặc bị hỏng. Mở file bằng Excel, chọn **Lưu thành (Save As)** dạng _Excel Workbook (.xlsx)_ rồi tải lại. Tốt nhất là dùng file mẫu tải từ màn này.

**Báo "File tối đa 10MB":** thường do file bị dán thêm ảnh hoặc nhiều định dạng thừa. Tải file mẫu mới và chỉ chép phần giá sang.

**Ghi xong mà khách vẫn không đặt được một ngày:** mở **"Giá & phòng trống"** và xem ngày đó. Có thể ngày đó đang **đóng bán** (file không tự mở lại ngày đang đóng), hoặc giá là 0 ("Liên hệ") vì nằm ở chỗ hở giữa các dòng.

**Chỉ cần đổi giá một hai ngày lẻ:** dùng lịch "Giá & phòng trống" sẽ nhanh hơn làm file. Xem [Nhập & quản lý phòng](phong.md).

**Vào màn nhập giá thì bị báo không có quyền:** bạn chỉ nhập giá được cho khách sạn **do chính bạn quản lý**.

**File có cột "Giá NET", "Giá CTV":** đó là file mẫu của quản trị viên. Nhà cung cấp không nhập hai giá này, nên hệ thống bỏ qua hai cột đó và báo trong khung vàng.

## Xem thêm

* [Nhập & quản lý phòng](phong.md) — lịch "Giá & phòng trống" để sửa từng ngày
* [Nhập hàng loạt bằng Excel](import-excel.md) — tạo khách sạn và phòng bằng file
* [Khu Nhà cung cấp (tổng quan)](./)
