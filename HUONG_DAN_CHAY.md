# Hướng dẫn chạy ExpiryCheck

Tài liệu này hướng dẫn chạy website ExpiryCheck trên máy Windows bằng VS Code
và Python.

## Cách 1: Chạy bằng Python trong VS Code

### Bước 1: Mở Terminal

Trong VS Code, chọn:

```text
Terminal → New Terminal
```

Hoặc nhấn:

```text
Ctrl + `
```

### Bước 2: Di chuyển Terminal vào đúng thư mục dự án

Chạy lệnh PowerShell sau:

```powershell
Set-Location -LiteralPath "D:\Ai\ADKTeam (4)\ADKTeam"
```

Có thể kiểm tra lại vị trí hiện tại bằng:

```powershell
Get-Location
```

Kết quả đúng phải là:

```text
D:\Ai\ADKTeam (4)\ADKTeam
```

### Bước 3: Khởi động web server

Chạy:

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

Nếu máy chỉ nhận lệnh `py`, dùng:

```powershell
py -m http.server 8080 --bind 127.0.0.1
```

Khi Terminal hiện nội dung tương tự sau thì server đã chạy:

```text
Serving HTTP on 127.0.0.1 port 8080 ...
```

Terminal không trả lại dấu nhắc lệnh trong lúc này là bình thường. Không đóng
Terminal vì server cần tiếp tục chạy.

### Bước 4: Mở website

Mở trình duyệt và truy cập một trong hai địa chỉ:

```text
http://127.0.0.1:8080/
```

```text
http://localhost:8080/
```

Có thể mở trực tiếp trang chủ bằng:

```text
http://localhost:8080/index.html
```

### Bước 5: Dừng server

Quay lại Terminal đang chạy server và nhấn:

```text
Ctrl + C
```

## Lệnh chạy nhanh

Mỗi lần mở lại VS Code, có thể chạy hai lệnh sau:

```powershell
Set-Location -LiteralPath "D:\Ai\ADKTeam (4)\ADKTeam"
python -m http.server 8080 --bind 127.0.0.1
```

Sau đó mở:

```text
http://localhost:8080/
```

## Cách 2: Chạy bằng extension Live Server

1. Mở mục Extensions trong VS Code.
2. Tìm và cài extension **Live Server** của Ritwick Dey.
3. Trong Explorer, nhấp chuột phải vào `index.html`.
4. Chọn **Open with Live Server**.
5. Trình duyệt thường sẽ mở một địa chỉ như:

```text
http://127.0.0.1:5500/index.html
```

Không cần chạy Python nếu đang dùng Live Server.

## Các lỗi thường gặp

### Mở `localhost` nhưng không thấy website

Phải nhập cả số cổng:

```text
http://localhost:8080/
```

Không chỉ nhập:

```text
http://localhost/
```

### Server chạy nhưng chỉ hiện danh sách thư mục

Nguyên nhân là server được khởi động ở thư mục cha, ví dụ `D:\Ai`.

Dừng server bằng `Ctrl + C`, sau đó chạy lại trong đúng thư mục:

```powershell
Set-Location -LiteralPath "D:\Ai\ADKTeam (4)\ADKTeam"
python -m http.server 8080 --bind 127.0.0.1
```

Nếu server hiện tại đang chạy từ `D:\Ai` và chưa muốn khởi động lại, có thể mở
tạm bằng URL:

```text
http://localhost:8080/ADKTeam%20(4)/ADKTeam/
```

Khuyến nghị vẫn là dừng server và chạy lại tại đúng thư mục dự án.

### Báo lỗi `python is not recognized`

Thử lệnh:

```powershell
py --version
```

Nếu lệnh trên hoạt động, chạy server bằng:

```powershell
py -m http.server 8080 --bind 127.0.0.1
```

Nếu cả `python` và `py` đều không hoạt động, cần cài Python từ trang chính thức
và bật tùy chọn thêm Python vào `PATH`, hoặc dùng Live Server.

### Báo cổng 8080 đang được sử dụng

Có thể một server cũ vẫn đang chạy. Dừng Terminal cũ bằng `Ctrl + C`, hoặc đổi
sang cổng khác:

```powershell
python -m http.server 8081 --bind 127.0.0.1
```

Sau đó mở:

```text
http://localhost:8081/
```

### CSS, JavaScript hoặc hình ảnh không hiển thị

- Đảm bảo server được chạy tại đúng thư mục có `index.html` và `assets/`.
- Không mở trực tiếp file bằng địa chỉ `file:///...`.
- Nhấn `Ctrl + F5` để tải lại và bỏ qua cache cũ.
- Kiểm tra URL đang dùng có đúng cổng của server hay không.

### Camera quét mã vạch không hoạt động

- Cho phép quyền camera khi trình duyệt hỏi.
- Dùng `http://localhost:8080/` hoặc `http://127.0.0.1:8080/` khi chạy local.
- Khi chạy trên internet, trang phải sử dụng HTTPS.
- Đảm bảo thiết bị có camera và camera không bị ứng dụng khác chiếm dụng.
- Nếu camera vẫn lỗi, thử Chrome hoặc Edge phiên bản mới.

### Thay đổi code nhưng trình duyệt chưa cập nhật

Nhấn:

```text
Ctrl + F5
```

Nếu vẫn chưa cập nhật, mở DevTools bằng `F12`, chọn tab **Network**, bật
**Disable cache**, rồi tải lại trang.

## Lưu ý về dữ liệu local

- Tài khoản, sản phẩm và đánh giá được lưu trong localStorage của trình duyệt.
- `localhost:8080` và `localhost:8081` được trình duyệt xem là hai origin khác
  nhau, vì vậy dữ liệu local không tự xuất hiện giữa hai cổng.
- `127.0.0.1:8080` và `localhost:8080` cũng có vùng localStorage riêng.
- Nên sử dụng nhất quán một địa chỉ, khuyến nghị:

```text
http://localhost:8080/
```

- Xóa dữ liệu website trong trình duyệt sẽ xóa tài khoản và sản phẩm đã lưu ở
  địa chỉ local đó.

## Chạy phiên bản GitHub Pages

Phiên bản đã triển khai được truy cập tại:

```text
https://trinhkiet1302.github.io/ExpiryCheck/
```

Các thay đổi local chỉ xuất hiện trên link này sau khi đã commit, push lên đúng
repository/branch dùng cho GitHub Pages và chờ quá trình deploy hoàn tất.

