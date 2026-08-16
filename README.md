# ExpiryCheck

Website tĩnh giúp kiểm tra và quản lý hạn sử dụng sản phẩm.

## Cấu trúc

```text
ExpiryCheck/
├── index.html                  # Trang chủ
├── kiemtrahsd.html             # Kiểm tra hạn dùng / quét mã vạch
├── tinhnang.html               # Quản lý sản phẩm
├── dangnhap.html               # Đăng nhập hồ sơ cục bộ
├── dangky.html                 # Tạo hồ sơ cục bộ
├── caidat.html                 # Cài đặt hồ sơ
├── huongdan.html               # Hướng dẫn
├── gioithieu.html              # Giới thiệu
├── hotro.html                  # Hỗ trợ và quy định
├── 404.html                    # Trang lỗi GitHub Pages
├── robots.txt                  # Chỉ dẫn cho công cụ tìm kiếm
├── sitemap.xml                 # Danh sách trang công khai
└── assets/
    ├── css/                    # Toàn bộ stylesheet
    ├── js/                     # Logic ứng dụng
    └── images/                 # Ảnh nền, favicon và social preview
```

## Phân chia logic JavaScript

- `auth.js`: hồ sơ cục bộ, đăng nhập, PBKDF2, đổi mật khẩu và xóa hồ sơ.
- `theme.js`: giao diện sáng/tối, đa ngôn ngữ, nhắc hạn và animation dùng chung.
- `userinfo.js`: thanh người dùng và modal thông tin.
- `kiemtrangay.js`: kiểm tra ngày, quét mã vạch và Open Food Facts.
- `tinhnang.js`: thêm, sửa, xóa, tìm kiếm và lọc sản phẩm.
- `reviews.js`: đánh giá được lưu trên thiết bị.
- `caidat.js`: tương tác của trang cài đặt.

## Chạy cục bộ

Nên mở website qua HTTP thay vì mở trực tiếp file:

```powershell
python -m http.server 8080
```

Sau đó truy cập `http://localhost:8080/`.

## Lưu ý dữ liệu

ExpiryCheck hiện là ứng dụng tĩnh. Hồ sơ, đánh giá và sản phẩm chỉ tồn tại trong
trình duyệt của thiết bị đang dùng. Mã vạch được gửi đến Open Food Facts khi
người dùng yêu cầu tra cứu. Không nên dùng lại mật khẩu quan trọng cho hồ sơ
ExpiryCheck.
