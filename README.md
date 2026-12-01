# 🍦 Website bán đồ uống giải khát Mixue Việt Nam
Bài tập lớn: Lập trình Web với PHP và MySQL (Học kì 2 - Năm 3 - Học viện Ngân hàng)

## Mục lục
* [Thông tin cơ bản](#thông-tin-cơ-bản)
* [Techstack](#techstack)
* [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)

## Thông tin cơ bản
Website bán đồ uống giải khát Mixue Việt Nam với các tính năng chính:
- Đăng ký, đăng nhập, quên mật khẩu với mã OTP gửi qua email, mật khẩu được hash bằng *Bcrypt* và *Argon2*, xác thực captcha khi đăng ký bằng [Cloudflare Turnstile](https://www.cloudflare.com/vi-vn/products/turnstile/)
- Lựa chọn cửa hàng, thêm sản phẩm vào giỏ hàng, tùy chỉnh số lượng và các option đường, đá
- Tự động tính phí vận chuyển theo khoảng cách từ cửa hàng tới địa chỉ nhận hàng bằng API của [Google Maps Platform](https://mapsplatform.google.com/)
- Thanh toán khi nhận hàng (COD) hoặc thanh toán trực tuyến qua [VNPAY](https://vnpay.vn/), áp dụng giảm giá thành viên và voucher khuyến mại
- Gửi đơn hàng vào group Telegram qua [Telegram Bot API](https://core.telegram.org/bots/api) để nhân viên nhận hoặc hủy đơn, tự động cập nhật trạng thái đơn hàng vào database
- Gửi email xác nhận tình trạng đơn hàng, tra cứu trạng thái và lịch sử đơn hàng
- Trang quản trị CRUD cửa hàng, nhân viên, sản phẩm, hóa đơn, tài khoản, thống kê và xuất báo cáo thu chi theo từng khoảng thời gian

### Disclaimer: Dự án này không phải là original content của nhóm mà chỉ là phiên bản chỉnh sửa của source đã có sẵn. Cảm ơn tới tác giả của project là [Nguyễn Hoài Nam](https://github.com/unclecatvn)

**Nhóm tác giả**
- [Nguyễn Hoàng Tâm](https://github.com/nghtamm)
- [Nguyễn Huy Phước](https://github.com/DurkYerunz)
- [Lương Ngọc Tuấn](https://github.com/TuanChill)

## Techstack
- HTML, CSS, JavaScript, Bootstrap
- Ngôn ngữ lập trình PHP 8.1, Laravel 10
- Laravel Admin, Laravel Horizon
- MySQL, Redis
- Amazon Web Services (AWS)

## Hướng dẫn sử dụng
Yêu cầu: [PHP 8.1+](https://www.php.net/downloads.php), [Composer](https://getcomposer.org/download/), MySQL, Redis

Cài đặt:
```bash
cp .env.example .env
composer install

# Khuyến cáo sử dụng WSL hoặc distro Linux để tránh xảy ra lỗi, nếu vẫn muốn tiếp tục cài đặt trên Windows
composer install --ignore-platform-reqs

php artisan key:generate
```

Chuẩn bị database và cấu hình:
- Import file `database/example/mixue.sql` vào MySQL
- Điền thông tin database, Redis, mail và các API key Google Maps, Cloudflare Turnstile, Telegram trong `.env`

Khởi chạy:
```bash
# Chạy migrations
php artisan migrate

# Chạy website tại http://localhost:8000, trang quản trị tại /admin
php artisan serve

# Chạy queue để xử lý các job nền như gửi email, tự động hủy đơn
php artisan queue:work

# Theo dõi queue bằng Laravel Horizon, không bắt buộc
php artisan horizon
```
