# Báo cáo thay đổi ExpiryCheck so với bản gốc

Ngày hoàn tất: **16/08/2026**  
Phạm vi: toàn bộ website tĩnh ExpiryCheck trong thư mục dự án hiện tại.

> Tài liệu này liệt kê các thay đổi đã thực hiện trong đợt rà soát, sửa lỗi,
> củng cố bảo mật, cải thiện giao diện, thêm animation, tối ưu hiệu năng và tổ
> chức lại cấu trúc file. Đây là báo cáo của mã nguồn local; website GitHub
> Pages chỉ nhận các thay đổi sau khi chúng được commit và push.

## 1. Tóm tắt kết quả

- Tổ chức lại toàn bộ CSS, JavaScript và hình ảnh vào thư mục `assets/`.
- Củng cố hệ thống tài khoản cục bộ, không còn lưu mật khẩu dạng rõ cho tài
  khoản mới.
- Tự chuyển tài khoản cũ đang dùng mật khẩu dạng rõ sang PBKDF2 sau khi đăng
  nhập thành công.
- Vá các điểm có nguy cơ DOM XSS trong luồng kiểm tra hạn dùng và dữ liệu động.
- Sửa và hoàn thiện luồng quét mã vạch, kiểm tra ngày, lưu sản phẩm, quản lý sản
  phẩm, đánh giá và cài đặt tài khoản.
- Thêm animation, responsive, dark mode, song ngữ, notification và các cải tiến
  accessibility.
- Tối ưu ảnh nền, thư viện bên ngoài và quá trình tải mã quét.
- Bổ sung metadata SEO, social preview, sitemap, robots và trang 404.
- Hoàn tất các vòng kiểm tra cú pháp, HTML/accessibility, liên kết asset, i18n,
  phạm vi biến JavaScript, regression tài khoản và HTTP local.

## 2. Cấu trúc file

### Trước khi sắp xếp

- CSS, JavaScript và hình ảnh nằm lẫn cùng các file HTML ở thư mục gốc.
- Trách nhiệm của các file logic chưa được mô tả tập trung.
- Một số tên file kiểm tra hạn dùng cũ và mới không thống nhất.

### Sau khi sắp xếp

```text
ExpiryCheck/
├── index.html
├── kiemtrahsd.html
├── tinhnang.html
├── dangnhap.html
├── dangky.html
├── caidat.html
├── huongdan.html
├── gioithieu.html
├── hotro.html
├── 404.html
├── README.md
├── BAO_CAO_THAY_DOI.md
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/
    │   ├── caidat.css
    │   ├── common.css
    │   ├── dangky.css
    │   ├── gioithieu.css
    │   ├── hotro.css
    │   ├── huongdan.css
    │   ├── kiemtrangay.css
    │   ├── login.css
    │   ├── style.css
    │   └── tinhnang.css
    ├── js/
    │   ├── auth.js
    │   ├── caidat.js
    │   ├── kiemtrangay.js
    │   ├── reviews.js
    │   ├── theme.js
    │   ├── tinhnang.js
    │   └── userinfo.js
    └── images/
        ├── ExpiryCheck.jpg
        ├── bg.webp
        └── og-expirycheck.jpg
```

- Giữ các file HTML chính ở thư mục gốc để không làm thay đổi URL GitHub Pages.
- Chuyển stylesheet vào `assets/css/`.
- Chuyển logic JavaScript vào `assets/js/`.
- Chuyển favicon và ảnh giao diện vào `assets/images/`.
- Cập nhật toàn bộ `href`, `src` và đường dẫn `url(...)` trong CSS.
- Các asset kiểm tra hạn dùng cũ `kthsd.css` và `kthsd.js` không còn được tham
  chiếu; luồng hiện tại dùng `kiemtrangay.css` và `kiemtrangay.js`.

## 3. Tài khoản và bảo mật đăng nhập

### `assets/js/auth.js`

- Thay lưu mật khẩu dạng rõ bằng PBKDF2-SHA256.
- Mỗi mật khẩu mới có salt ngẫu nhiên 16 byte.
- Dùng 310.000 vòng PBKDF2 và hash 32 byte.
- Không tạo trường mật khẩu dạng rõ cho tài khoản mới.
- Tự nhận diện tài khoản cũ còn trường `password`.
- Chỉ sau khi xác minh đăng nhập đúng mới chuyển tài khoản cũ sang hash.
- Xóa trường mật khẩu dạng rõ sau khi migration thành công.
- So sánh hash theo cách không thoát sớm để giảm rò rỉ timing đơn giản.
- Chuẩn hóa username, email và họ tên trước khi kiểm tra/lưu.
- Chặn username hoặc email trùng không phân biệt chữ hoa/chữ thường.
- Giới hạn và kiểm tra dữ liệu hồ sơ/mật khẩu đầu vào.
- `getCurrentUser()` chỉ trả thông tin công khai, không trả hash hoặc salt.
- Thêm `updateUserProfile()`.
- Thêm `changeUserPassword()`.
- Thêm `deleteUserAccount()`.
- Khi đổi họ tên, đồng bộ tên tác giả trên các đánh giá cũ.
- Khi xóa tài khoản, xóa session, sản phẩm và đánh giá thuộc tài khoản đó.
- Đọc JSON tài khoản an toàn khi dữ liệu localStorage lỗi hoặc sai định dạng.

### `dangnhap.html`

- Thêm metadata, favicon, referrer policy và stylesheet theo cấu trúc mới.
- Bổ sung label, autocomplete và thuộc tính ARIA cho form.
- Chuyển đăng nhập sang xử lý bất đồng bộ để hỗ trợ Web Crypto.
- Hiển thị trạng thái đang xử lý và vô hiệu hóa nút trong lúc đăng nhập.
- Thêm validation trước khi gọi logic tài khoản.
- Hỗ trợ tham số `next` để quay lại trang người dùng định truy cập.
- Chỉ cho phép `next` thuộc danh sách trang nội bộ, tránh open redirect.
- Bổ sung ghi chú rằng hồ sơ chỉ được lưu trên trình duyệt hiện tại.

### `dangky.html`

- Sửa cấu trúc form đăng ký khiến nút submit trước đây có thể bị đặt sai trong
  phần tử thông báo lỗi.
- Dùng stylesheet đăng ký riêng tại `assets/css/dangky.css`.
- Thêm label, autocomplete, mô tả lỗi, ARIA và validation.
- Kiểm tra họ tên, username, email, mật khẩu và xác nhận mật khẩu.
- Thêm giới hạn độ dài phù hợp với logic trong `auth.js`.
- Chuyển đăng ký sang xử lý bất đồng bộ.
- Thêm trạng thái loading/busy trong lúc PBKDF2 đang chạy.
- Giữ tham số `next` khi chuyển giữa đăng ký và đăng nhập.
- Bổ sung thông báo về giới hạn của tài khoản lưu cục bộ.

## 4. Trang cài đặt tài khoản

### `caidat.html`

- Bổ sung metadata và cập nhật toàn bộ đường dẫn asset.
- Chuẩn hóa cấu trúc form thông tin cá nhân và đổi mật khẩu.
- Thêm `type="button"` cho các nút không dùng để submit.
- Thêm autocomplete phù hợp cho mật khẩu hiện tại và mật khẩu mới.
- Bổ sung modal xác nhận xóa tài khoản có role, nhãn và mô tả ARIA.
- Modal đóng được đặt `aria-hidden="true"` và `inert`.
- Loại bỏ style inline, chuyển phần trình bày sang CSS.

### `assets/js/caidat.js`

- Kết nối form hồ sơ với `updateUserProfile()`.
- Kết nối form mật khẩu với `changeUserPassword()`.
- Kết nối xác nhận xóa với `deleteUserAccount()`.
- Chuyển đổi mật khẩu và xóa tài khoản sang luồng async.
- Thêm validation và thông báo lỗi cụ thể.
- Quản lý trạng thái loading để tránh gửi thao tác nhiều lần.
- Đọc danh sách sản phẩm an toàn khi JSON localStorage bị hỏng.
- Thêm focus trap cho modal xóa.
- Hỗ trợ phím Escape và trả focus về nút đã mở modal.
- Đồng bộ `inert` và `aria-hidden` khi mở/đóng modal.

## 5. Kiểm tra hạn sử dụng và quét mã vạch

### `kiemtrahsd.html`

- Bổ sung title, description, theme color, referrer policy và favicon.
- Thống nhất Font Awesome 7.0.1 và thêm SRI.
- Bỏ tải `html5-qrcode` ngay khi mở trang.
- Cập nhật đường dẫn CSS/JS theo cấu trúc `assets/`.
- Thêm `main`, label, mô tả, ARIA live region và role cho các nhóm điều khiển.
- Bỏ inline event handler khỏi các tab và nút.
- Scanner khi ẩn được đồng bộ `aria-hidden` và `inert`.
- Modal thông tin người dùng có cấu trúc accessible hơn.

### `assets/js/kiemtrangay.js`

- Không còn đưa tên sản phẩm, barcode hoặc dữ liệu Open Food Facts trực tiếp
  vào `innerHTML`.
- Dùng DOM API và `textContent` để dựng kết quả quét/kiểm tra.
- Chuẩn hóa và giới hạn độ dài tên sản phẩm, barcode và dữ liệu bên ngoài.
- Thêm hàm đọc/ghi JSON an toàn.
- Kiểm tra shape của dữ liệu trước khi sử dụng.
- Chặn lưu sản phẩm nếu chưa đăng nhập.
- Xóa hoàn toàn cơ chế lưu theo key tài khoản khách.
- Kiểm tra định dạng ngày theo lịch thực tế.
- Chặn ngày không tồn tại như 31/02.
- Chặn ngày sản xuất sau ngày hết hạn.
- Chặn ngày sản xuất nằm trong tương lai.
- Áp dụng validation cả khi xem kết quả lẫn khi lưu sản phẩm.
- Ghi nhớ tên barcode nhập tay để dùng lại trong lần quét sau.
- Quản lý tuần tự thao tác mở/dừng camera để tránh race condition.
- Tự dừng camera khi đổi tab hoặc rời trang.
- Chặn xử lý lặp khi camera trả nhiều kết quả liên tiếp.
- Lazy-load `html5-qrcode@2.3.8` chỉ khi người dùng mở tab quét.
- Thêm SHA-384 SRI và `crossOrigin="anonymous"` cho script tải động.
- Thêm timeout 10 giây cho Open Food Facts.
- Xử lý trường hợp API lỗi, timeout hoặc không tìm thấy sản phẩm.
- Bỏ toàn bộ inline handler liên quan tới scanner.

## 6. Quản lý sản phẩm

### `tinhnang.html`

- Bổ sung metadata, favicon và asset path mới.
- Thống nhất Font Awesome và SRI.
- Thêm landmark `main`.
- Cải thiện nhãn cho tìm kiếm, bộ lọc, chip trạng thái và bảng.
- Thêm min/max/maxlength cho các trường sản phẩm.
- Sửa ký tự thừa từng xuất hiện trong markup.
- Modal sản phẩm, modal người dùng và modal yêu cầu đăng nhập dùng `inert`.
- Empty state dùng thuộc tính `hidden` thay vì style inline.
- Người chưa đăng nhập được chuyển tới đăng nhập với `next=tinhnang.html`.

### `assets/js/tinhnang.js`

- Kiểm tra người dùng trước khi khởi tạo trang quản lý.
- Đọc danh sách sản phẩm trong `try/catch`.
- Loại bỏ bản ghi có cấu trúc hoặc ngày không hợp lệ.
- Chuẩn hóa id, tên, danh mục, số lượng, ngày và barcode.
- Giới hạn tên 120 ký tự, danh mục 60 ký tự và số lượng tối đa 999.999.
- Thêm kiểm tra ngày theo lịch thực tế, bao gồm năm nhuận.
- Dùng ngày địa phương thay vì cắt ngày UTC khi mở form thêm mới.
- Bắt lỗi khi localStorage đầy hoặc bị trình duyệt chặn.
- Bổ sung nhãn và `type="button"` cho nút sửa/xóa động.
- Bỏ `onclick` khỏi HTML động.
- Dùng event delegation cho thao tác sửa và xóa sản phẩm.
- Không còn đưa `openEdit` và `deleteProduct` ra phạm vi `window`.
- Tách tên helper initials của trang để tránh xung đột với `userinfo.js`.
- Bỏ phần xử lý modal người dùng bị trùng; giao trách nhiệm đó cho
  `userinfo.js`.
- Đồng bộ `inert`, `aria-hidden`, Escape và focus cho modal sản phẩm.
- Render lại nội dung động sau khi đổi ngôn ngữ.

## 7. Đánh giá người dùng

### `assets/js/reviews.js`

- Đọc JSON đánh giá trong `try/catch`.
- Chỉ giữ các đánh giá có rating từ 1 đến 5 và comment hợp lệ.
- Chuẩn hóa dữ liệu đánh giá cũ và bổ sung id nếu thiếu.
- Bắt lỗi khi lưu localStorage thất bại.
- Escape họ tên, initials, nội dung đánh giá và id trước khi render.
- Chỉ hiển thị nút sửa/xóa cho đúng chủ sở hữu.
- Kiểm tra lại quyền sở hữu tại thời điểm sửa/xóa.
- Giữ thông báo thành công sau khi render lại form.
- Đổi tên storage constant thành `REVIEWS_STORAGE_KEY` để không xung đột với
  `REVIEWS_KEY` trong `auth.js` khi hai script được tải cùng trang.
- Kiểm tra round-trip lưu/đọc và escape nội dung đã đạt.

## 8. Theme, ngôn ngữ, thông báo và animation chung

### `assets/js/theme.js`

- Đọc theme, ngôn ngữ và trạng thái notification bằng `try/catch`.
- Ghi cài đặt an toàn khi localStorage bị chặn.
- Bổ sung dịch `data-i18n-aria-label`.
- Đồng bộ đủ 262 khóa tiếng Việt và 262 khóa tiếng Anh.
- Sửa khóa role người dùng bị tham chiếu sai.
- Cập nhật nội dung mô tả theo đúng mô hình dữ liệu cục bộ.
- Không còn tuyên bố đánh giá được chia sẻ toàn cầu.
- Nêu rõ barcode được gửi tới Open Food Facts khi tra cứu.
- Nêu rõ không thể khôi phục mật khẩu từ máy chủ.
- Hoàn thiện notification hạn dùng:
  - chỉ chạy khi người dùng bật quyền thông báo;
  - kiểm tra sản phẩm của tài khoản hiện tại;
  - đếm sản phẩm đã hết hạn và sắp hết hạn trong 7 ngày;
  - tối đa một thông báo mỗi ngày trên mỗi tài khoản;
  - dùng ngày địa phương thay vì ngày UTC;
  - bắt lỗi khi trình duyệt không thể tạo notification.
- Cập nhật icon notification theo đường dẫn mới.
- Thêm reveal animation bằng `IntersectionObserver`.
- Thêm stagger delay nhẹ giữa các card.
- Tự hiển thị nội dung ngay nếu trình duyệt không hỗ trợ observer.
- Tôn trọng `prefers-reduced-motion`.

### `assets/js/userinfo.js`

- Escape toàn bộ nội dung hồ sơ trước khi đưa vào template HTML.
- Đọc số lượng sản phẩm an toàn khi JSON lỗi.
- Sửa khóa dịch role sang khóa tồn tại trong từ điển.
- Hỗ trợ mở user chip bằng Enter hoặc Space.
- Thêm `aria-haspopup`, tabindex và role phù hợp.
- Đồng bộ `inert`/`aria-hidden` khi mở và đóng modal.
- Focus nút đóng khi modal mở.
- Hỗ trợ click overlay và phím Escape.
- Trả focus về user chip sau khi đóng modal.

## 9. Giao diện, responsive và accessibility

### CSS dùng chung

- Hiện đại hóa màu sắc, shadow, border radius và trạng thái tương tác.
- Bổ sung `:focus-visible` cho nút, link và thành phần điều khiển.
- Thêm animation xuất hiện, hover, active và chuyển modal.
- Tách nút điều hướng khách thành hai nút riêng `Đăng Nhập` và `Đăng Ký`;
  nút đăng nhập dùng kiểu viền, nút đăng ký dùng nền chính để phân cấp rõ ràng.
- Thêm class dùng chung cho reveal animation.
- Thêm class thay thế các style inline cũ.
- Thêm giao diện cho trang 404.
- Bổ sung media query cho màn hình nhỏ.
- Thêm quy tắc `prefers-reduced-motion` để tắt/giảm animation.

### Các stylesheet theo trang

- `assets/css/style.css`: trang chủ, hero, feature card, review và responsive.
- `assets/css/login.css`: trang đăng nhập.
- `assets/css/dangky.css`: trang đăng ký với bố cục riêng.
- `assets/css/tinhnang.css`: bảng, bộ lọc, thống kê và modal sản phẩm.
- `assets/css/kiemtrangay.css`: tab quét/thủ công, scanner và kết quả.
- `assets/css/caidat.css`: các panel hồ sơ, mật khẩu và danger zone.
- `assets/css/huongdan.css`: guide card, step và nội dung hướng dẫn.
- `assets/css/gioithieu.css`: trang giới thiệu.
- `assets/css/hotro.css`: tab hỗ trợ, FAQ, điều khoản và contact card.
- `assets/css/common.css`: navbar, modal, dark mode, quick settings, animation
  và các thành phần dùng chung.

### Cải thiện accessibility toàn site

- Bổ sung `main` landmark cho các trang nội dung.
- Thêm `type="button"` cho nút không submit.
- Thêm label hoặc tên truy cập cho các input/control.
- Sửa các trường hợp dùng `aria-label` không đúng loại phần tử.
- Modal đóng không còn để các control bên trong nhận focus nhờ `inert`.
- Đồng bộ `aria-hidden` khi modal/scanner mở hoặc đóng.
- Modal trả focus về trigger khi đóng.
- FAQ hỗ trợ Enter và Space.
- Tab hỗ trợ có role, `aria-selected`, `aria-controls` và panel tương ứng.
- Các trạng thái kết quả quan trọng dùng vùng thông báo phù hợp.
- Link mở tab mới có `rel="noopener noreferrer"`.
- Loại bỏ inline event attribute trong HTML và template JavaScript.

## 10. Nội dung và tính minh bạch

- Nêu rõ ExpiryCheck hiện là ứng dụng tĩnh.
- Hồ sơ, sản phẩm và đánh giá chỉ tồn tại trong localStorage của trình duyệt.
- Xóa dữ liệu trình duyệt có thể làm mất dữ liệu không thể khôi phục.
- Tài khoản local không tương đương hệ thống xác thực máy chủ.
- Khuyến cáo không dùng lại mật khẩu quan trọng.
- Nêu rõ barcode được gửi tới Open Food Facts khi người dùng yêu cầu tra cứu.
- Mô tả notification đúng hành vi: kiểm tra khi website được mở, không tuyên bố
  chạy nền khi trang đã đóng.
- Điều chỉnh nội dung hỗ trợ, FAQ, điều khoản và giới thiệu cho nhất quán.

## 11. Hiệu năng và dependency

- Chuyển `bg.jpg` 453.091 byte sang `assets/images/bg.webp` 287.714 byte.
- Dung lượng ảnh nền giảm khoảng 36%.
- Thêm preload ảnh nền trên trang chủ.
- Thêm preconnect tới CDN Font Awesome.
- Chuẩn hóa toàn site về Font Awesome 7.0.1.
- Thêm SHA-512 SRI, `crossorigin="anonymous"` và referrer policy cho Font
  Awesome.
- Lazy-load thư viện scanner thay vì tải ở lần hiển thị đầu.
- Pin `html5-qrcode` tại phiên bản 2.3.8.
- Thêm SHA-384 SRI cho đúng nội dung thư viện scanner trên CDN.
- Thêm timeout cho API Open Food Facts để không treo giao diện vô hạn.

## 12. SEO và chia sẻ mạng xã hội

- Bổ sung `meta description` cho các trang chính.
- Bổ sung `theme-color`.
- Bổ sung referrer policy.
- Thêm canonical URL cho trang chủ.
- Thêm Open Graph title, description, URL và image.
- Thêm Twitter Card metadata.
- Tạo `assets/images/og-expirycheck.jpg` đúng kích thước 1200 × 630.
- Social card được tạo riêng theo nhận diện xanh teal và nội dung tiếng Việt của
  ExpiryCheck.
- Thêm `robots.txt`.
- Thêm `sitemap.xml` với các trang công khai.
- Thêm `404.html` đồng bộ giao diện và có link quay về trang chủ.

## 13. Thay đổi theo từng file HTML

| File | Thay đổi chính |
| --- | --- |
| `index.html` | Metadata SEO/social, preload ảnh, feature card thành link, landmark, modal accessible, nội dung minh bạch và asset path mới. |
| `kiemtrahsd.html` | Metadata, label/ARIA, scanner inert, bỏ handler inline, bỏ tải scanner ban đầu và asset path mới. |
| `tinhnang.html` | Metadata, bảng/bộ lọc accessible, giới hạn input, modal inert, empty state semantic và sửa markup thừa. |
| `dangnhap.html` | Form accessible, async login, loading state, validation và allowlist `next`. |
| `dangky.html` | Sửa cấu trúc submit, form accessible, async PBKDF2, validation và giữ `next`. |
| `caidat.html` | Form hồ sơ/mật khẩu, modal xóa accessible, autocomplete và loại bỏ inline style. |
| `huongdan.html` | Metadata, main landmark, modal accessible, nội dung và liên kết được chuẩn hóa. |
| `gioithieu.html` | Metadata, cấu trúc semantic, modal accessible và phần góp ý không còn dùng form giả. |
| `hotro.html` | Metadata, tab accessible, FAQ bàn phím, điều khoản minh bạch và bỏ onclick inline. |
| `404.html` | File mới cho GitHub Pages, đồng bộ theme và nút quay về trang chủ. |

## 14. File mới được bổ sung

- `README.md`: mô tả cấu trúc, trách nhiệm JavaScript, cách chạy local và giới
  hạn dữ liệu.
- `BAO_CAO_THAY_DOI.md`: tài liệu hiện tại.
- `404.html`: trang lỗi tùy chỉnh.
- `robots.txt`: hướng dẫn crawler và liên kết sitemap.
- `sitemap.xml`: danh sách trang công khai.
- `assets/images/og-expirycheck.jpg`: ảnh chia sẻ mạng xã hội.
- `assets/images/bg.webp`: phiên bản WebP tối ưu của ảnh nền.

## 15. File được di chuyển hoặc thay thế

- Các file CSS ở thư mục gốc được chuyển vào `assets/css/`.
- Các file JavaScript ở thư mục gốc được chuyển vào `assets/js/`.
- `ExpiryCheck.jpg` được chuyển vào `assets/images/ExpiryCheck.jpg`.
- `bg.jpg` được chuyển đổi và thay bằng `assets/images/bg.webp`.
- `kthsd.css`/`kthsd.js` cũ không còn được tham chiếu; trang kiểm tra dùng bộ
  `kiemtrangay.css`/`kiemtrangay.js` hiện tại.
- `bg.jpg` gốc vẫn có thể khôi phục từ lịch sử Git nếu cần.

## 16. Các kiểm tra đã chạy

### HTML và accessibility

- Kiểm tra 10 file HTML bằng `html-validate`.
- Tắt riêng hai quy tắc chỉ liên quan phong cách viết `doctype` và void tag.
- Kết quả các quy tắc markup/accessibility còn lại: **0 lỗi**.
- Không còn button thiếu `type` trong các vị trí được rà soát.
- Không còn inline style mục tiêu, raw `&`, trailing whitespace hoặc ARIA misuse.
- Toàn bộ id trong từng trang là duy nhất.
- Toàn bộ `label[for]` trỏ tới id tồn tại.
- Toàn bộ `aria-controls`, `aria-labelledby` và `aria-describedby` trỏ tới id
  tồn tại.

### JavaScript

- `node --check` đạt cho cả 7 file JavaScript ngoài.
- Parse thành công 10 inline script trong 10 file HTML.
- Ghép phạm vi các script theo đúng từng trang và kiểm tra lại bằng `vm.Script`.
- Kết quả: 10 trang không còn xung đột khai báo biến global lexical.
- Không còn inline event handler trong HTML hoặc template JavaScript.
- `git diff --check` đạt; chỉ có cảnh báo Git về chuẩn hóa LF/CRLF trên Windows.

### Tài khoản

- Đăng ký tài khoản mới: đạt.
- Xác nhận không lưu plaintext: đạt.
- Kiểm tra salt 16 byte/hash 32 byte/310.000 vòng: đạt.
- Đăng nhập sai và đúng: đạt.
- Migration tài khoản plaintext cũ: đạt.
- Cập nhật hồ sơ và đồng bộ đánh giá: đạt.
- Đổi mật khẩu sai, trùng và đúng: đạt.
- Mật khẩu cũ bị vô hiệu sau khi đổi: đạt.
- Xóa tài khoản sai và đúng mật khẩu: đạt.
- Xóa đúng dữ liệu của tài khoản, giữ dữ liệu người khác: đạt.
- `getCurrentUser()` không trả credential: đạt.

### Kiểm tra hạn dùng và scanner

- Không còn `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`
  hoặc `eval` trong checker.
- Không còn key lưu sản phẩm khách.
- JSON lỗi được fallback an toàn.
- Validation ngày sai lịch và NSX sau HSD: đạt.
- URL scanner được pin đúng phiên bản.
- SRI scanner khớp chính xác byte CDN đã kiểm tra.
- Open Food Facts endpoint mẫu trả HTTP 200 và có sản phẩm.
- Các target DOM, label và ARIA của trang kiểm tra đều tồn tại.

### Cấu trúc, liên kết và i18n

- 10 file HTML và 10 stylesheet đã được rà đường dẫn local.
- Không có asset path bị gãy.
- Không còn CSS/JS/ảnh ứng dụng nằm lẫn ở thư mục gốc.
- 262 khóa tiếng Việt và 262 khóa tiếng Anh khớp nhau.
- Tất cả khóa i18n được tham chiếu đều tồn tại.
- Link `target="_blank"` có `noopener noreferrer`.

### HTTP local

- Đã chạy website bằng HTTP local.
- 18 trang/asset chính được yêu cầu thử.
- Tất cả trả HTTP `200`.

## 17. Giới hạn còn lại cần hiểu đúng

- Đây vẫn là website tĩnh dùng localStorage, không phải hệ thống tài khoản có
  backend và database.
- PBKDF2 giảm rủi ro so với plaintext nhưng không biến localStorage thành nơi
  lưu credential an toàn tương đương máy chủ.
- Dữ liệu không tự đồng bộ giữa trình duyệt hoặc thiết bị.
- Xóa dữ liệu website trong trình duyệt có thể làm mất hồ sơ và sản phẩm.
- Notification chỉ có thể kiểm tra khi website đang được mở; chưa có service
  worker chạy nền khi trang đóng.
- Việc quét camera thực tế vẫn cần thử trên thiết bị có camera, HTTPS và quyền
  truy cập camera.
- Tên sản phẩm từ barcode phụ thuộc dữ liệu và khả năng hoạt động của Open Food
  Facts.
- Không nên tuyên bố website tuyệt đối không còn lỗ hổng; kết quả hiện tại là
  các lỗi đã biết trong phạm vi rà soát đã được xử lý và các kiểm tra nêu trên
  đều đạt.

## 18. Trạng thái triển khai

- Toàn bộ thay đổi đang nằm trong working tree local.
- Chưa tạo commit thay cho chủ dự án.
- Chưa push lên repository từ đợt sửa này.
- Link `https://trinhkiet1302.github.io/ExpiryCheck/` chỉ hiển thị phiên bản mới
  sau khi chủ dự án commit/push đúng branch đang dùng cho GitHub Pages và chờ
  GitHub Pages build hoàn tất.
