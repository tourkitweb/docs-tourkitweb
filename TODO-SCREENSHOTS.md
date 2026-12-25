# DANH SÁCH ẢNH CẦN CHỤP BỔ SUNG

> File này là **ghi chú công việc nội bộ**, không nằm trong `SUMMARY.md` nên GitBook không xuất bản ra ngoài.
> Xóa file này khi đã chụp xong toàn bộ.

**Đã chụp tự động 6/53 ảnh (20/07/2026).** Còn lại **47 ảnh** đang bị chặn bởi 3 nguyên nhân dưới đây — xử lý xong thì chạy lại script là chụp được hết.

## Trạng thái sau lần chạy tự động

| Trang | Xong | Còn | Vướng gì |
|---|---|---|---|
| `du-thuyen.md` | 5/5 | 0 | — |
| `xe.md` | 1/5 | 4 | thiếu quyền `car_*` |
| `thuyen.md` | 0/5 | 5 | thiếu quyền `boat_*` |
| `khong-gian.md` | 0/4 | 4 | thiếu quyền `space_*` |
| `chuyen-bay.md` | 0/5 | 5 | thiếu quyền `flight_*` |
| `don-hang.md` | 0/2 | 2 | ảnh chụp được nhưng **lộ email/SĐT khách** |
| `slide-item.md` | 0/5 | 5 | thiếu bảng DB `bc_slide_items`, `bc_slide_categories` |
| `khoa-hoc.md` | 0/6 | 6 | module chưa bật trong theme |
| `tai-san.md` | 0/6 | 6 | module chưa bật trong theme |
| `doi-ngu.md` | 0/3 | 3 | module chưa bật trong theme |
| `ket-noi-khach-san.md` | 0/4 | 4 | app Pro chưa cài |
| `bao-mat-2-lop.md` | 0/3 | 3 | tài khoản chưa được cấp QR |
| `tich-hop/hoa-don-dien-tu-misa.md` | 0/5 | 5 | trang mới (24/08/2026), chưa chụp lần nào |

### Nguyên nhân 1 — Thiếu quyền (18 ảnh)
Role `administrator` (id 1) trong bảng `core_role_permissions` có `cruise_*` nhưng **không có** `car_*`, `boat_*`, `space_*`, `flight_*`.
Truy cập các trang đó bị đá về trang chủ (trả HTTP 200 nên **dễ tưởng nhầm là chụp thành công** — script đã có bước kiểm tra URL cuối để bắt lỗi này).
→ Cần cấp thêm quyền cho role, hoặc dùng tài khoản super-admin có đủ quyền.

### Nguyên nhân 2 — Module chưa bật trong theme (15 ảnh)
Theme đang dùng là `Themes\Euphoria`. Danh sách module bật nằm ở `themes/Euphoria/ThemeProvider.php`.
File này **không khai báo** `Course`, `Property`, `Team` (dù thư mục `modules/Course`, `modules/Property`, `modules/Team` có tồn tại) → route 404.
`HotelConnect` là app Pro, chưa cài trên máy local.

### Nguyên nhân 3 — Thiếu bảng DB / dữ liệu (8 ảnh)
- `slide-item`: 4 trang đều lỗi 500, log báo `Table 'bc_slide_items' doesn't exist` → chưa chạy migration của module.
- `slide-item` ảnh trang chủ: chưa có dữ liệu nên dải logo đối tác không hiện.
- `bao-mat-2-lop`: tài khoản hiện báo *"Bạn chưa được cấp QR"* → cần super-admin cấp QR trước mới có ảnh mã QR + khóa bí mật. Ảnh Google Authenticator trên điện thoại thì **phải chụp tay**, không tự động được.

### Riêng `don-hang.md`
Ảnh chụp được và đúng trang, nhưng danh sách đơn hàng hiển thị **email và số điện thoại khách** (`devqanh@gmail.com`, `0345678912`, `anh@gmail.com`, `0987657535`...). Chưa chèn vào tài liệu. Cần làm mờ hoặc thay bằng dữ liệu mẫu trước khi dùng.

### Script chụp tự động
Đã viết sẵn, chạy bằng Playwright, tự đăng nhập + ẩn thanh debugbar + kiểm tra trang có thật rồi mới chụp:
`%TEMP%\claude\c--laragon-www-core-travel-cms\<session>\scratchpad\shoot3.mjs` (kèm `shots.json` là danh sách 51 vị trí).

---

**Tổng ban đầu: 53 vị trí ảnh trên 12 trang** (các trang module mới, trước đây chưa có tài liệu nên chưa có ảnh).

## Cách nhận biết chỗ cần chèn ảnh

Mọi vị trí đều có cùng một định dạng, tìm bằng cách gõ `📷` là ra hết:

```markdown
> 📷 *[Cần chụp màn hình: mô tả màn hình cần chụp]*
```

Khi có ảnh, **thay nguyên dòng đó** bằng:

```markdown
![](../.gitbook/assets/<tên-file-ảnh>.png)
```

Lệnh liệt kê lại toàn bộ vị trí còn thiếu bất cứ lúc nào:

```bash
grep -rn "📷" --include="*.md" .
```

## Quy ước đặt tên ảnh

Ảnh cũ theo hệ `pgXXX-N.png` (số trang trong file PDF gốc). Ảnh mới **không nên** theo hệ này vì không có trang PDF tương ứng. Đề xuất đặt theo module cho dễ tra:

```
xe-01.png, xe-02.png, ...
du-thuyen-01.png, ...
```

Tất cả ảnh để chung trong thư mục `.gitbook/assets/`.

---

# CHECKLIST THEO TRANG

## Khối Sản phẩm

### `khoi-san-pham/xe.md` — 5 ảnh
- [ ] dòng 13 — menu Xe đang mở ở cột trái, thấy đủ 5 mục con
- [ ] dòng 31 — danh sách xe tại **Xe > Tất cả xe**, thấy ô tìm kiếm, cột chọn, danh sách
- [ ] dòng 62 — **Xe > Thêm xe mới**, thấy rõ các tab Nội dung, Địa điểm, Giá, Thuộc tính
- [ ] dòng 115 — **Xe > Thuộc tính**
- [ ] dòng 131 — **Xe > Cập nhật giá**, thấy lưới lịch theo tháng và giá trên từng ô ngày

### `khoi-san-pham/thuyen.md` — 5 ảnh
- [ ] dòng 23 — menu Thuyền đang mở, thấy đủ 5 mục con
- [ ] dòng 41 — danh sách tại **Thuyền > Tất cả thuyền**
- [ ] dòng 65 — **Thuyền > Thêm thuyền mới**, thấy các tab Nội dung, Địa điểm, Giá, Thuộc tính
- [ ] dòng 129 — **Thuyền > Thuộc tính**
- [ ] dòng 145 — **Thuyền > Cập nhật giá**, thấy lưới lịch theo tháng

### `khoi-san-pham/du-thuyen.md` — 5 ảnh
- [ ] dòng 18 — menu Du thuyền đang mở, đầy đủ mục con
- [ ] dòng 42 — **Thêm du thuyền mới**, các ô thông tin cơ bản
- [ ] dòng 69 — khu vực khai báo danh sách **phòng/cabin** trong trang sửa du thuyền
- [ ] dòng 94 — **Du thuyền > Cập nhật giá**, lịch theo ngày + ô nhập giá/số phòng
- [ ] dòng 104 — **Du thuyền > Khôi phục**, danh sách đã xóa

### `khoi-san-pham/khong-gian.md` — 4 ảnh
- [ ] dòng 16 — menu Không gian đang mở, đầy đủ mục con
- [ ] dòng 38 — **Thêm không gian mới**, các ô thông tin cơ bản
- [ ] dòng 82 — **Không gian > Cập nhật giá**, lịch theo ngày + ô nhập giá
- [ ] dòng 92 — **Không gian > Khôi phục**

### `khoi-san-pham/chuyen-bay.md` — 5 ảnh
- [ ] dòng 18 — menu Chuyến bay đang mở, đầy đủ mục con
- [ ] dòng 48 — **Chuyến bay > Hãng hàng không**
- [ ] dòng 56 — **Chuyến bay > Sân bay**
- [ ] dòng 62 — **Chuyến bay > Loại ghế**
- [ ] dòng 72 — **Thêm chuyến bay mới**, các ô hãng bay, sân bay đi/đến, giờ bay

### `khoi-san-pham/khoa-hoc.md` — 6 ảnh
- [ ] dòng 13 — menu Khóa học đang mở, thấy đủ 5 mục con
- [ ] dòng 33 — **Khóa học > Tất cả các khóa học**
- [ ] dòng 59 — **Khóa học > Add new course** (nhãn hiện tiếng Anh trên giao diện)
- [ ] dòng 99 — **Khóa học > Danh mục**
- [ ] dòng 123 — **Khóa học > Cấp độ**
- [ ] dòng 136 — **Khóa học > Thuộc tính**

### `khoi-san-pham/tai-san.md` — 6 ảnh
- [ ] dòng 13 — menu Tài sản đang mở, thấy đủ 5 mục con
- [ ] dòng 40 — **Tài sản > Tất cả các tài sản**
- [ ] dòng 66 — **Thêm tài sản mới**, thấy các tab Nội dung, Địa điểm, Giá, Thuộc tính
- [ ] dòng 123 — **Tài sản > Thuộc tính**
- [ ] dòng 139 — **Tài sản > Danh mục**
- [ ] dòng 159 — **Tài sản > Liên hệ tài sản**, bảng danh sách yêu cầu liên hệ

### `khoi-san-pham/don-hang.md` — 2 ảnh
- [ ] dòng 24 — danh sách **Đơn hàng**
- [ ] dòng 64 — trang chi tiết / chỉnh sửa một đơn hàng

## Nhà cung cấp (khu frontend /vendor — thêm 22/07/2026)

> Các trang này chụp bằng **tài khoản nhà cung cấp đã mua gói dịch vụ** (không phải admin). Nếu tài khoản chưa có gói còn hiệu lực, thanh menu chỉ hiện 3 mục và không vào được Hotel/Tour để chụp.

**HOÀN TẤT (22/07/2026).** Đã chèn 8 ảnh. 2 ảnh còn lại (form đăng ký NCC + wizard thêm phòng) — user quyết định **bỏ, không cần ảnh**, đã xoá placeholder khỏi trang. Mục Nhà cung cấp không còn chỗ nào chờ ảnh.

- [x] README — `/vendor/dashboard` → `ncc-dashboard.webp`
- [x] khách sạn — danh sách → `ncc-ks-danh-sach.png`
- [x] khách sạn — wizard → `ncc-ks-wizard.png`
- [x] phòng — danh sách → `ncc-ks-phong-danh-sach.png`
- [x] phòng — lịch "Giá & phòng trống" → `ncc-phong-lich-gia.webp`
- [x] tour — danh sách → `ncc-tour-danh-sach.png`
- [x] tour — wizard → `ncc-tour-wizard.png`
- [x] tour — "Lịch giá & chỗ" → `ncc-tour-lich-gia.png`

### Nhập hàng loạt bằng Excel (`import-excel.md` — thêm 24/07/2026) — CHỜ 3 ẢNH

> Chụp ở màn `/vendor/khach-san` hoặc `/vendor/tour` bằng tài khoản NCC có gói.

- [ ] 2 nút "Tải file mẫu" + "Import Excel" ở đầu màn danh sách → `ncc-import-nut.png`
- [ ] Cửa sổ Import (ô chọn file + ô tích "Thay thế toàn bộ lịch khởi hành" — chụp ở màn Tour) → `ncc-import-cua-so.png`
- [ ] Bảng kết quả sau khi import (các ô thống kê tạo mới/cập nhật/bỏ qua) → `ncc-import-ket-qua.png`

### Yêu cầu thanh toán & đối soát (`nha-cung-cap/thanh-toan.md` — thêm 03/09/2026) — CHỜ 3 ẢNH

> Chụp ở `/vendor/payouts` bằng tài khoản NCC đã có gói **và đã bán được ít nhất 1 đơn ở trạng thái được tính tiền**, nếu không khung "Create request" chỉ hiện "Your balance is zero".
> **Che số tài khoản ngân hàng và tên chủ tài khoản thật** — dùng số giả trước khi chụp.

- [ ] Cửa sổ **Setup payout accounts** (bảng phương thức + ô nhập thông tin tài khoản) → `ncc-payout-tai-khoan.png`
- [ ] Cửa sổ **Create payout request** (4 ô: Available for payout, Amount, Method, Note to admin) → `ncc-payout-tao-yeu-cau.png`
- [ ] Bảng **Payout history** có ít nhất 2 dòng ở 2 trạng thái khác nhau → `ncc-payout-lich-su.png`

### Nhập bảng giá phòng từ Excel (`nha-cung-cap/nhap-bang-gia-excel.md` — thêm 13/12/2026) — CHỜ 6 ẢNH

> Chụp bằng tài khoản NCC có gói, ở một khách sạn **đã có phòng** và **không** phải khách sạn đối tác. Site đang ở chế độ "chỉ loại giá" (chỉ bán đại lý + bật Loại giá) thì màn này bị chặn — chụp ở site khác.
> Ảnh xem trước nên dùng file có 2–3 phòng, có dòng Tết đè dòng mùa (để cột "Đêm dùng" hiện dạng `5/7`). **Đừng bấm "Ghi lên web" trên site thật của khách** chỉ để chụp ảnh khung xanh — dùng site thử.

- [ ] Đầu màn "Giá & phòng trống", thấy dòng link "Quản lý phòng · Nhập bảng giá từ Excel" → `ncc-bang-gia-loi-vao.png`
- [ ] Màn "Nhập bảng giá từ Excel" với 3 ô (Tải file mẫu / Điền giá / Tải lên và xem trước) → `ncc-bang-gia-tai-len.png`
- [ ] Trang GIÁ PHÒNG trong Excel đã điền vài dòng, đang mở danh sách thả xuống ở cột Phòng → `ncc-bang-gia-file-mau.png`
- [ ] Màn xem trước KHÔNG lỗi: 6 ô số + thẻ một phòng + thanh "Ghi lên web" → `ncc-bang-gia-xem-truoc.png`
- [ ] Màn xem trước CÓ lỗi: khung đỏ "Có … lỗi" + ô "Tải lên file đã sửa" → `ncc-bang-gia-loi.png`
- [ ] Khung xanh "Đã ghi bảng giá: … phòng, … đêm" sau khi ghi → `ncc-bang-gia-xong.png`
## Khối Hệ thống

### `khoi-he-thong/slide-item.md` — 5 ảnh
- [ ] dòng 17 — **dải logo đối tác chạy ngang trên trang chủ website** (ảnh ngoài web, không phải admin — để khách hình dung "slide item" là cái gì)
- [ ] dòng 27 — menu Slide item đang mở, thấy đủ 3 mục con
- [ ] dòng 45 — **Slide item > Danh mục**
- [ ] dòng 68 — **Slide item > Tất cả item**, bảng cột Ảnh, Tiêu đề, Danh mục, Thứ tự, Trạng thái
- [ ] dòng 83 — **Thêm slide item**, các ô Tiêu đề, Nhãn, Danh mục, Hình ảnh, URL liên kết, Mô tả, Thứ tự, Trạng thái

### `khoi-he-thong/ket-noi-khach-san.md` — 4 ảnh
- [ ] dòng 17 — trang chính mục **Kết nối khách sạn**
- [ ] dòng 46 — **Cài đặt API**
- [ ] dòng 71 — **Cấu hình giá**
- [ ] dòng 94 — **Nhật ký API**

> ⚠️ Đây là app Pro `HotelConnect`. Nếu chưa bật trên máy local thì **không chụp được** — cần bật app trước hoặc lấy ảnh từ site thật.

### `khoi-he-thong/doi-ngu.md` — 3 ảnh
- [ ] dòng 13 — mục Đội ngũ trong menu trái, nhóm Hệ thống
- [ ] dòng 27 — danh sách thành viên, cột Ảnh, Tên, Chức danh, Thứ tự, Trạng thái
- [ ] dòng 37 — **Thêm thành viên**, các ô Họ và tên, Chức danh, Ảnh đại diện, Thứ tự sắp xếp, Trạng thái

### `khoi-he-thong/bao-mat-2-lop.md` — 3 ảnh
- [ ] dòng 23 — **Bảo mật 2 lớp > 2FA của tôi**, hiện mã QR và ô nhập mã 6 số
- [ ] dòng 91 — giao diện **Google Authenticator trên điện thoại**, mã 6 số + vòng tròn đếm ngược *(ảnh chụp điện thoại, không phải màn hình máy tính)*
- [ ] dòng 111 — trang 2FA của tôi hiện mã QR cùng **khóa bí mật** dạng chữ và số

> ⚠️ **Che/làm mờ mã QR và khóa bí mật thật trước khi đăng.** Ai quét được mã đó sẽ tạo được mã đăng nhập vào tài khoản.

---

# LƯU Ý KHI CHỤP

1. **Che dữ liệu nhạy cảm** — email/SĐT khách thật, mã QR 2FA, khóa bí mật, API key, số tài khoản ngân hàng.
2. **Dùng dữ liệu mẫu trông hợp lý** — tên tour thật, giá thật. Ảnh có "test test 123" làm khách mất tin tưởng.
3. **Chụp đủ ngữ cảnh** — nên thấy cả menu trái để khách biết mình đang ở đâu.
4. **Thống nhất độ rộng trình duyệt** (gợi ý 1440px) để ảnh đều nhau.
5. **Ngôn ngữ giao diện để tiếng Việt**, trừ các nhãn vốn hiện tiếng Anh (Custom Fields, Field Groups, Add New Group, Add new course) — với các nhãn đó chụp đúng như giao diện thật, vì tài liệu đã ghi rõ chúng hiện tiếng Anh.

# PHƯƠNG ÁN TỰ ĐỘNG CHỤP

Máy đã có sẵn **Playwright 1.61.1**, site local chạy tại `http://localhost`, trang đăng nhập `/login`, admin ở `/admin`.
Có thể viết script tự đăng nhập rồi chụp lần lượt từng trang. **Cần: tài khoản admin local.**

Điều kiện: các module Xe / Thuyền / Du thuyền / Không gian / Chuyến bay / Khóa học / Tài sản phải **đang được bật** thì mới vào chụp được — nếu module tắt, menu không hiện.

## Trang mới: Hoá đơn điện tử MISA (24/08/2026)

`khoi-he-thong/tich-hop/hoa-don-dien-tu-misa.md` — cần 5 ảnh:

| # | Chụp gì | Ghi chú khi chụp |
|---|---|---|
| 1 | Mục "Kết nối MISA meInvoice" + kết quả bấm **Kiểm tra kết nối** (khung xanh) | **Che ClientSecret và mật khẩu**; mã số thuế demo thì để nguyên |
| 2 | Ô **Mẫu hoá đơn** đang xổ danh sách | Cho thấy vài dòng có nhãn *không mã CQT* / *chưa phát hành* |
| 3 | Bảng **Thuế suất theo loại dịch vụ** + ô "Giá bán đã bao gồm VAT" | Đặt mỗi loại một mức khác nhau cho dễ hiểu |
| 4 | Panel **Hoá đơn điện tử MISA** trong chi tiết đơn, sau khi bấm Xem trước | Chọn đơn có khách yêu cầu hoá đơn công ty |
| 5 | Màn **Nhật ký hoá đơn** | Cần có ít nhất 1 dòng xanh và 1 dòng đỏ; **che email khách** |

## Mục mới 02/10/2026: Đăng bài chuẩn SEO + trang theo địa điểm + kích thước ảnh

Cần **14 ảnh mới + chụp lại 2 ảnh cũ**. SEO Pro nay bật sẵn ở mọi site (miễn phí, từ 02/10/2026) — không cần cấu hình gì để có bảng chấm điểm.

| # | Tệp : dòng | Chụp gì | Ghi chú khi chụp |
|---|---|---|---|
| 1 | `khoi-noi-dung/tin-tuc.md`:208 | Bước 5 Thêm tin tức — **chụp lại** `pg046-0.png` | Ảnh cũ còn khung tên "Công cụ tìm kiếm" — nay là khung "SEO" có Focus Keyphrase + SEO Score |
| 2 | `khoi-noi-dung/tin-tuc.md`:186 | Khung **"Địa điểm liên quan"** ở cột phải màn viết bài | Đã chọn 2 địa điểm |
| 3 | `khoi-noi-dung/tin-tuc.md`:247 | Khung **SEO** bản Pro dưới khung Nội dung tin tức | Điền sẵn Focus Keyphrase để SEO Analysis có đủ chấm xanh / cam / đỏ |
| 4 | `khoi-noi-dung/tin-tuc.md`:308 | Ô **"Paragraph"** đang xổ danh sách Heading |  |
| 5 | `khoi-noi-dung/tin-tuc.md`:356 | Cửa sổ **"Insert/Edit Image"** | Ô Image description đã điền |
| 6 | `khoi-noi-dung/tin-tuc.md`:362 | Cửa sổ **"Search Engine Optimization"**, tab Chung | Thấy bộ đếm …/60 và …/155 |
| 7 | `khoi-san-pham/dia-diem.md`:213 | Trang tổng hợp **/location/da-nang** ngoài website | Dải ảnh bìa có nút "… khách sạn / … tour / … bài viết" + khối "Bài viết về Đà Nẵng". Địa điểm phải có ảnh banner và ít nhất 1 bài đã gắn |
| 8 | `khoi-san-pham/khach-san.md`:235 | Trang **/khach-san/da-nang** ngoài website | Tiêu đề, dòng số lượng, ô sắp xếp, lưới thẻ |
| 9 | `khoi-san-pham/tour.md`:179 | Tab **Location** của màn sửa tour | Ô "Điểm đến" + "Các điểm đến khác" đã chọn 2 nơi |
| 10 | `khoi-he-thong/menu.md`:109 | Mục địa điểm trong màn sửa menu, ô **"Khi bấm, mở trang"** đang xổ | Thấy đủ các lựa chọn |
| 11 | `khoi-san-pham/khach-san.md`:145 | Màn sửa khách sạn dạng **tab** (cột tab trái + nút "Lưu thay đổi" ở chân) | Mở tab Chung |
| 12 | `khoi-san-pham/khach-san.md`:213 | **Chụp lại** `pg075-0.png` | Ảnh cũ là bố cục xếp chồng + cột phải "Publish" — nay là tab **Trạng thái** > khung "Xuất bản" |
| 13 | `khoi-he-thong/seo.md`:14 | Trang **SEO Settings** — khung "Chặn Google khi đang lên bài" + khung "Sitemap" (ô "Bật Sitemap", bảng Sitemap Files) | Chụp lúc chế độ chặn đang TẮT; nếu chụp lúc bật thì có thêm dải đỏ |
| 14 | `khoi-he-thong/seo.md`:31 | Nút đỏ **"Đang chặn Google"** trên thanh đầu trang quản trị | Chèn ảnh ngay dưới dòng này. Bật tạm chế độ chặn để chụp, chụp xong **nhớ tắt** |
| 15 | `khoi-noi-dung/phuong-tien.md`:107 | Thông báo **"Không xoá … ảnh vì đang được dùng"** sau khi bấm Xóa tệp | Chọn 1 ảnh đang làm ảnh đại diện khách sạn + 1 ảnh thừa rồi bấm Xóa tệp |
| 16 | `khoi-noi-dung/phuong-tien.md`:134 | Trang **Phương tiện > Thùng rác** | Có cả dòng "Còn file", "Mất file" và cột "Đang được dùng ở" |

## Đợt cập nhật 25/12/2026: đối chiếu lại toàn bộ menu quản trị

Bảng dưới liệt kê **mọi** chỗ còn chờ ảnh trong các trang được sửa hoặc thêm đợt này, gồm cả vài chỗ cũ đã có ở các bảng trên. Nếu số dòng lệch nhau thì lấy theo bảng này. Nhớ che khoá kết nối, mật khẩu, email và số điện thoại khách.

| # | Tệp : dòng | Chụp gì |
|---|---|---|
| 1 | `bang-dieu-khien/co-so-dai-ly.md`:13 | _\[Cần chụp màn hình: màn Cơ sở đại lý có 2–3 cơ sở, thấy khung trạng thái "Đang chạy" và nút Thêm cơ sở] |
| 2 | `bang-dieu-khien/co-so-dai-ly.md`:48 | _\[Cần chụp màn hình: Cài đặt > Chung & giao diện > Trang đối tác, khối "Đại lý theo cơ sở"] |
| 3 | `bang-dieu-khien/co-so-dai-ly.md`:64 | _\[Cần chụp màn hình: form thêm cơ sở, đã điền tên và tên miền con] |
| 4 | `bang-dieu-khien/co-so-dai-ly.md`:85 | _\[Cần chụp màn hình: khu đại lý ở một cơ sở, thấy dải "Đang làm việc tại …" và nút Chuyển cơ sở] |
| 5 | `bang-dieu-khien/co-so-dai-ly.md`:106 | _\[Cần chụp màn hình: màn Thống kê theo cơ sở, thấy bảng so sánh các cơ sở] |
| 6 | `bang-dieu-khien/quan-ly-dai-ly.md`:29 | _\[Cần chụp màn hình: menu Quản lý Đại lý đang mở, thấy đủ các mục con] |
| 7 | `bang-dieu-khien/quan-ly-dai-ly.md`:85 | _\[Cần chụp màn hình: trang Người dùng > Yêu cầu nâng cấp, một hồ sơ đại lý đang chờ, thấy ô chọn hạng và nút duyệt] |
| 8 | `bang-dieu-khien/quan-ly-dai-ly.md`:128 | _\[Cần chụp màn hình: hộp Điều chỉnh số dư, đang chọn Cộng thêm vào ví, thấy ô số tiền, số dư sau điều chỉnh và ô lý do] |
| 9 | `bang-dieu-khien/quan-ly-dai-ly.md`:246 | _\[Cần chụp màn hình: trang sửa một hạng đại lý, phần Mức riêng theo sản phẩm và khối Điều chỉnh trên giá đại lý] |
| 10 | `bang-dieu-khien/quan-ly-dai-ly.md`:333 | _\[Cần chụp màn hình: màn Duyệt nạp tay cho đại lý, tab Chờ tôi duyệt, một yêu cầu thấy tiến trình duyệt và nút Duyệt / Từ chối] |
| 11 | `bang-dieu-khien/quan-ly-dai-ly.md`:352 | _\[Cần chụp màn hình: Báo cáo đại lý, tab Tổng quan, thấy bộ lọc và các thẻ số] |
| 12 | `bang-dieu-khien/quan-ly-dai-ly.md`:383 | _\[Cần chụp màn hình: màn Phân cấp đại lý, cây mở ra ít nhất 2 cấp, thấy nút Đổi cấp trên và Tỉ lệ chia cho cấp dưới] |
| 13 | `bang-dieu-khien/quan-ly-dai-ly.md`:419 | _\[Cần chụp màn hình: trang chi tiết một công ty đại lý, thấy chế độ ví, trần số nhân viên và bảng nhân viên] |
| 14 | `bang-dieu-khien/quan-ly-dai-ly.md`:441 | _\[Cần chụp màn hình: màn Ví cần xử lý có ít nhất một đơn, thấy cột lý do và hai nút xử lý] |
| 15 | `bang-dieu-khien/quan-ly-dai-ly.md`:468 | _\[Cần chụp màn hình: màn Yêu cầu đặt phòng, phần Xác nhận / báo hết phòng đang mở] |
| 16 | `bang-dieu-khien/quan-ly-dai-ly.md`:485 | _\[Cần chụp màn hình: màn Giữ chỗ nghi spam, tab Chờ xem xét, thấy nút Cấm giữ tour này và Bỏ qua] |
| 17 | `bang-dieu-khien/quan-ly-dai-ly.md`:506 | _\[Cần chụp màn hình: form sửa tour, phần giá, thấy ô Giá đại lý / khách] |
| 18 | `bang-dieu-khien/tich-diem.md`:18 | _\[Cần chụp màn hình: trang Sổ giao dịch điểm] |
| 19 | `bang-dieu-khien/tich-diem.md`:45 | _\[Cần chụp màn hình: trang cài đặt Tích điểm khách hàng] |
| 20 | `bang-dieu-khien/tich-diem.md`:87 | _\[Cần chụp màn hình: form Cộng/trừ điểm thủ công] |
| 21 | `bang-dieu-khien/tich-diem.md`:103 | _\[Cần chụp màn hình: form thêm hạng thành viên, thấy phần mức giảm theo dịch vụ] |
| 22 | `bang-dieu-khien/tich-diem.md`:113 | _\[Cần chụp màn hình: trang Khách hàng theo hạng] |
| 23 | `chuong-trinh-dai-ly.md`:71 | _\[Cần chụp màn hình: khu đại lý trên máy tính, thấy thanh menu dịch vụ và menu tài khoản đang mở] |
| 24 | `chuong-trinh-dai-ly.md`:141 | _\[Cần chụp màn hình: trang chốt đơn ở bước Thanh toán, thấy hai lựa chọn Trừ ví và Cổng thanh toán khác] |
| 25 | `chuong-trinh-dai-ly.md`:197 | _\[Cần chụp màn hình: trang chi tiết một khu vui chơi trong khu đại lý, thấy loại vé, số vé và Giá của bạn] |
| 26 | `chuong-trinh-dai-ly.md`:214 | _\[Cần chụp màn hình: trang chi tiết một gói eSIM trong khu đại lý, thấy số eSIM, Giá của bạn và ô Gửi mã QR cho] |
| 27 | `chuong-trinh-dai-ly.md`:523 | _\[Cần chụp màn hình: form Tạo tài khoản nhân viên, thấy phần tỷ lệ theo dịch vụ] |
| 28 | `khoi-he-thong/cai-dat.md`:33 | _\[Cần chụp màn hình: trang Cài đặt với cột trái chia 5 nhóm và ô "Tìm cài đặt..."] |
| 29 | `khoi-he-thong/cai-dat.md`:116 | _\[Cần chụp màn hình: trang Chân trang, phần "Thông tin doanh nghiệp" và "Kiểu chân trang đang dùng"] |
| 30 | `khoi-he-thong/cai-dat.md`:195 | _\[Cần chụp màn hình: trang Cài đặt Email, khung "Kiểm tra Email" với nút "Gửi thử Email" — che mật khẩu] |
| 31 | `khoi-he-thong/cai-dat.md`:318 | _\[Cần chụp màn hình: khung cấu hình OnePay trong Cấu hình thanh toán — che hết các khoá] |
| 32 | `khoi-he-thong/huong-dan-cai-dat.md`:13 | _\[Cần chụp màn hình: trang Hướng dẫn cài đặt với thanh tiến độ "Đã xong x/y việc" và ba tab lọc] |
| 33 | `khoi-he-thong/huong-dan-cai-dat.md`:63 | _\[Cần chụp màn hình: một việc "tick tay" có ô Ghi chú và nút "Đánh dấu đã xong"] |
| 34 | `khoi-he-thong/nguoi-dung.md`:309 | _\[Cần chụp màn hình: trang Yêu cầu nâng cấp tài khoản, có cả yêu cầu nhà cung cấp và đại lý] |
| 35 | `khoi-he-thong/seo.md`:14 | *[Cần chụp màn hình: trang SEO Settings — phần "Chặn Google khi đang lên bài" và phần "Sitemap" với ô "Bật Sitemap"] |
| 36 | `khoi-he-thong/seo.md`:105 | *[Cần chụp màn hình: trang Cài đặt SEO — khung "Tệp llms.txt" với ô Giới thiệu thêm và Link thêm] |
| 37 | `khoi-he-thong/tich-hop/openai.md`:15 | _\[Cần chụp màn hình: trang Tích hợp > OpenAI, phần trên cùng — che các khoá] |
| 38 | `khoi-he-thong/tich-hop/openai.md`:58 | _\[Cần chụp màn hình: khung "Trợ lý tư vấn trên website" trong trang Tích hợp > OpenAI] |
| 39 | `khoi-he-thong/tich-hop/tourkit-don-hang.md`:38 | _\[Cần chụp màn hình: khung Kết nối TourKit — che link webhook và mã bảo mật] |
| 40 | `khoi-he-thong/tich-hop/tourkit-don-hang.md`:52 | _\[Cần chụp màn hình: khung "Theo loại dịch vụ" và "Phiếu thu"] |
| 41 | `khoi-he-thong/tich-hop/tourkit-don-hang.md`:87 | _\[Cần chụp màn hình: trang Nhật ký đẩy đơn TourKit — che tên khách] |
| 42 | `khoi-he-thong/tich-hop/zalo-zns.md`:13 | *[Cần chụp màn hình: khung Zalo ZNS trong trang Thông báo xác nhận đơn hàng, che các ô khoá] |
| 43 | `khoi-he-thong/tich-hop/zalo-zns.md`:84 | *[Cần chụp màn hình: phần "Tham số mẫu tin" đã điền mã ngắn, thấy nút "Gửi thử"] |
| 44 | `khoi-noi-dung/tin-tuc.md`:188 | *[Cần chụp màn hình: khung "Địa điểm liên quan" ở cột phải màn viết bài, đã chọn 2 địa điểm] |
| 45 | `khoi-noi-dung/tin-tuc.md`:249 | *[Cần chụp màn hình: khung Xuất bản của màn sửa bài viết, đang chọn "Hẹn giờ đăng" và có ô ngày giờ] |
| 46 | `khoi-noi-dung/tin-tuc.md`:287 | *[Cần chụp màn hình: khung SEO bản Pro ngay dưới khung Nội dung tin tức — thấy ô Focus Keyphrase, thanh SEO Score, Google Preview và vài dòng SEO Analysis xanh/cam/đỏ] |
| 47 | `khoi-noi-dung/tin-tuc.md`:348 | *[Cần chụp màn hình: ô "Paragraph" ở đầu thanh công cụ khung soạn thảo đang xổ danh sách Heading 1 … Heading 6] |
| 48 | `khoi-noi-dung/tin-tuc.md`:396 | *[Cần chụp màn hình: cửa sổ "Insert/Edit Image" với ô Source đã có ảnh và ô Image description đã điền mô tả] |
| 49 | `khoi-noi-dung/tin-tuc.md`:402 | *[Cần chụp màn hình: cửa sổ "Search Engine Optimization" đang mở tab "Chung" — thấy ô "Cho phép search engine index?", Focus Keyphrase, SEO Title có bộ đếm …/60, Meta Description có bộ đếm …/155] |
| 50 | `khoi-san-pham/dich-vu-san-bay.md`:11 | *[Cần chụp màn hình: menu Dịch vụ sân bay đang mở, thấy đủ các mục con] |
| 51 | `khoi-san-pham/dich-vu-san-bay.md`:73 | *[Cần chụp màn hình: trang Cài đặt kết nối, che các ô khoá] |
| 52 | `khoi-san-pham/dich-vu-san-bay.md`:133 | *[Cần chụp màn hình: trang Sản phẩm & giá, có một dòng "Đang bán" và một dòng "Không" kèm lý do] |
| 53 | `khoi-san-pham/dich-vu-san-bay.md`:183 | *[Cần chụp màn hình: chi tiết một yêu cầu dịch vụ, thấy khung "Nội dung gửi Airport Connects" và khung "Phục vụ được"] |
| 54 | `khoi-san-pham/du-thuyen.md`:64 | *[Cần chụp màn hình: màn sửa một du thuyền, thấy hàng tab Thông tin – Loại cabin – Gói dịch vụ – Bảng giá – Dịch vụ đi kèm – Lịch & giá theo ngày] |
| 55 | `khoi-san-pham/esim.md`:16 | *[Cần chụp màn hình: menu eSIM du lịch đang mở và màn Tổng quan — dòng số dư ví, bốn thẻ chỉ số] |
| 56 | `khoi-san-pham/esim.md`:81 | *[Cần chụp màn hình: màn Cài đặt API eSIM — phần Kết nối Bluesim và Chốt an toàn, che khoá API] |
| 57 | `khoi-san-pham/esim.md`:107 | *[Cần chụp màn hình: màn Cấu hình giá eSIM — khung Cách tính giá bán, Mức mặc định và khung Xem thử] |
| 58 | `khoi-san-pham/esim.md`:148 | *[Cần chụp màn hình: chi tiết một đơn eSIM cần xử lý — dòng lý do, nút Giao lại, nút Đã xử lý tay; che thông tin khách] |
| 59 | `khoi-san-pham/esim.md`:173 | *[Cần chụp màn hình: màn SIM đã bán — cột Dung lượng, Hoàn tiền và nút Huỷ & hoàn; che serial và thông tin khách] |
| 60 | `khoi-san-pham/khach-san.md`:153 | *[Cần chụp màn hình: màn sửa khách sạn — cột tab bên trái (Chung, Địa điểm, Giá cả, Danh mục, Trạng thái, SEO) và nút "Lưu thay đổi" ở chân] |
| 61 | `khoi-san-pham/khach-san.md`:244 | *[Cần chụp màn hình: trang /khach-san/da-nang ngoài website — tiêu đề "Khách sạn Đà Nẵng", dòng số lượng, ô sắp xếp và lưới thẻ khách sạn] |
| 62 | `khoi-san-pham/khach-san.md`:332 | *[Cần chụp màn hình: màn Khách sạn > Thương hiệu, bảng có vài thương hiệu kèm logo và số khách sạn] |
| 63 | `khoi-san-pham/khach-san.md`:353 | *[Cần chụp màn hình: form Thêm tag phòng với phần chọn biểu tượng, màu chữ và khung Xem trước] |
| 64 | `khoi-san-pham/khach-san.md`:405 | *[Cần chụp màn hình: màn Cập nhật giá của khách sạn ở chế độ "Xem dạng bảng", thấy vài phòng và các hàng Số phòng mở bán / Còn lại / Đã bán] |
| 65 | `khoi-san-pham/khach-san.md`:427 | *[Cần chụp màn hình: màn "Nhập bảng giá từ Excel" trong khu quản trị với ba ô 1. Tải file mẫu, 2. Điền giá, 3. Tải lên và xem trước] |
| 66 | `khoi-san-pham/khach-san.md`:464 | *[Cần chụp màn hình: tab "Loại giá" của màn sửa khách sạn, có 2–3 thẻ loại giá] |
| 67 | `khoi-san-pham/su-kien.md`:65 | *[Cần chụp màn hình: trang Thêm vé mới — khung Giá cả, phần Vé với một loại vé đã điền giá và số lượng] |
| 68 | `khoi-san-pham/su-kien.md`:106 | *[Cần chụp màn hình: Cập nhật giá của Vé nhập tay — lịch và hộp "Thông tin ngày" đang mở] |
| 69 | `khoi-san-pham/thi-thuc.md`:17 | _\[Cần chụp màn hình: trang Tất cả visa] |
| 70 | `khoi-san-pham/thi-thuc.md`:39 | _\[Cần chụp màn hình: trang Loại visa, thấy khung thêm bên trái và bảng bên phải] |
| 71 | `khoi-san-pham/thi-thuc.md`:78 | _\[Cần chụp màn hình: form thêm visa, khối Nội dung visa] |
| 72 | `khoi-san-pham/thi-thuc.md`:95 | _\[Cần chụp màn hình: phần cài đặt Thị thực] |
| 73 | `khoi-san-pham/tien-ve-bat-thuong.md`:13 | _\[Cần chụp màn hình: trang Tiền về bất thường, thấy các thẻ ở trên và vài dòng trong bảng] |
| 74 | `khoi-san-pham/tien-ve-bat-thuong.md`:82 | _\[Cần chụp màn hình: cột Xử lý của một dòng, mở phần Lập phiếu hoàn] |
| 75 | `khoi-san-pham/tour.md`:110 | *[Cần chụp màn hình: màn sửa tour — cột tab bên trái đủ các tab Chung, Lịch trình, Chính sách & lưu ý, Hình ảnh…] |
| 76 | `khoi-san-pham/tour.md`:216 | *[Cần chụp màn hình: tab "Giá cả" của màn sửa tour, khung "Giảm giá theo số người" có một dòng loại "Giá bán mỗi khách"] |
| 77 | `khoi-san-pham/tour.md`:253 | *[Cần chụp màn hình: tab Địa điểm của màn sửa tour — ô "Điểm đến" và ô "Các điểm đến khác" đã chọn 2 nơi] |
| 78 | `khoi-san-pham/tour.md`:329 | *[Cần chụp màn hình: trang sửa một mẫu nội dung, có các dòng của mẫu và danh sách "Tour đang dùng mẫu này"] |
| 79 | `khoi-san-pham/tour.md`:331 | *[Cần chụp màn hình: tab "Chính sách & lưu ý" của màn sửa tour, khung "Dùng mẫu có sẵn" đang tích một mẫu] |
| 80 | `khoi-san-pham/tour.md`:397 | *[Cần chụp màn hình: màn Cập nhật giá của tour ở chế độ "Xem dạng bảng"] |
| 81 | `khoi-san-pham/tour.md`:407 | *[Cần chụp màn hình: khung "Lịch khởi hành & giá" trong tab Cập nhật giá của màn sửa tour] |
| 82 | `khoi-san-pham/ve-doi-tac.md`:13 | *[Cần chụp màn hình: menu Vé đối tác đang mở và màn Tổng quan với năm thẻ chỉ số] |
| 83 | `khoi-san-pham/ve-doi-tac.md`:73 | *[Cần chụp màn hình: Cài đặt API vé đối tác — phần kết nối, webhook và chính sách huỷ; che khoá và mật khẩu] |
| 84 | `khoi-san-pham/ve-doi-tac.md`:99 | *[Cần chụp màn hình: Cấu hình giá vé đối tác — khung Cách tính giá bán và một khu đang mở "Đặt giá vé"] |
| 85 | `khoi-san-pham/ve-doi-tac.md`:135 | *[Cần chụp màn hình: chi tiết đơn vé — khung Thao tác và khung Ba trục trạng thái; che thông tin khách và mã vé] |
| 86 | `khoi-san-pham/ve-doi-tac.md`:147 | *[Cần chụp màn hình: màn Phiếu hoàn tiền, thẻ Còn nợ khách; che thông tin khách] |
| 87 | `khoi-san-pham/ve-doi-tac.md`:166 | *[Cần chụp màn hình: màn Đối soát công nợ — bộ lọc kỳ, tổng phải trả và nút Tải Excel] |
| 88 | `khoi-san-pham/ve-may-bay-bgt.md`:144 | *[Cần chụp màn hình: màn Xuất vé theo PNR với một kết quả tìm được và nút "Xuất vé"; che thông tin khách] |
| 89 | `khoi-san-pham/xe-dua-don.md`:16 | *[Cần chụp màn hình: menu Xe đưa đón đang mở, thấy đủ các mục con] |
| 90 | `khoi-san-pham/xe-dua-don.md`:80 | *[Cần chụp màn hình: trang Thử hỏi giá đã có bảng kết quả] |
| 91 | `khoi-san-pham/xe-dua-don.md`:90 | *[Cần chụp màn hình: đầu trang Cài đặt, thấy danh sách "Điều kiện mở bán" và nút "Mở bán cho khách"] |
| 92 | `khoi-san-pham/xe-dua-don.md`:111 | *[Cần chụp màn hình: trang Đơn xe, nhóm "Cần người"] |
| 93 | `khoi-san-pham/yeu-cau-huy-don.md`:11 | _\[Cần chụp màn hình: trang Yêu cầu huỷ đơn của đại lý, tab Chờ duyệt có ít nhất một yêu cầu] |
| 94 | `khoi-san-pham/yeu-cau-huy-don.md`:50 | _\[Cần chụp màn hình: khối "Huỷ đơn đã thanh toán" trong Cài đặt > Đại lý] |
| 95 | `khoi-san-pham/yeu-cau-huy-don.md`:84 | _\[Cần chụp màn hình: phần Xử lý của một yêu cầu, thấy ô Phí huỷ, Ghi chú, Lý do từ chối và hai nút] |
| 96 | `tinh-nang-ai/ai-cho-admin.md`:43 | _\[Cần chụp màn hình: khung "Trợ lý tư vấn trên website" đã điền mẫu] |
| 97 | `tinh-nang-ai/ai-cho-admin.md`:81 | _\[Cần chụp màn hình: ô cấu hình khối Lên lịch trình AI trong Trình tạo mẫu] |
| 98 | `tinh-nang-ai/ai-cho-enduser.md`:22 | _\[Cần chụp màn hình: khối Lên lịch trình AI ở bước Điểm đến, tab Trong nước] |
| 99 | `tinh-nang-ai/ai-cho-enduser.md`:45 | _\[Cần chụp màn hình: phần Kết quả với một ngày lịch trình và khung Chi phí ước tính] |
| 100 | `tinh-nang-ai/ai-cho-enduser.md`:115 | _\[Cần chụp màn hình: khung chat Trợ lý tư vấn đang gợi ý khách sạn kèm thẻ sản phẩm] |
