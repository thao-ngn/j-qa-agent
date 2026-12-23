# Tài khoản và xác thực

Khảo sát 21/12/2026 · https://e-commerce-dev.hoctest.com/my-account/

## Mục lục

- [Trang và URL](#trang-và-url)
- [Thành phần chính](#thành-phần-chính)
- [Ghi chú kiểm thử](#ghi-chú-kiểm-thử)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Trang và URL

| Trang | URL | Ghi chú |
| --- | --- | --- |
| My Account | `/my-account/` (id 8) | Chưa đăng nhập: hiện 2 cột Login + Register |
| Lost password | `/my-account/lost-password/` | Trả 200 |
| Trang con khi đã đăng nhập | `/my-account/orders/`, `/downloads/`, `/edit-address/`, `/edit-account/` | Trả 200; chưa đăng nhập `/customer-logout/` về `/my-account/` |

## Thành phần chính

| Form | Trường / nút | Ghi chú |
| --- | --- | --- |
| Login | `Username or email address` *, `Password` *, checkbox `Remember me`, nút `Log in`, link `Lost your password?` | Bắt buộc ghi `* Required`; nonce `woocommerce-login-nonce` |
| Register | `Email address` * (trường duy nhất), nút `Register` | Mật khẩu hệ thống gửi qua email; link privacy policy tới `/?page_id=3` |
| Lost password | `Username or email` *, nút `Reset password` | Gửi link tạo mật khẩu mới qua email |

- Không có captcha, 2FA hay đăng nhập mạng xã hội.

## Ghi chú kiểm thử

- Cần tài khoản customer + email thuộc team để test login, logout, quên mật khẩu, đăng ký.
- Case validate: bỏ trống, email sai định dạng, email đã tồn tại, sai mật khẩu.
- Chưa xác minh: thông báo lỗi khi sai mật khẩu; nội dung dashboard và trang đơn hàng (chưa có tài khoản test).

## Tài liệu liên quan

- [cart-checkout.md](cart-checkout.md) — đăng nhập ảnh hưởng checkout
- [api-reference.md](api-reference.md) — REST `hoctest-pg/v1/login`
- [site-overview.md](site-overview.md) — menu My Account
