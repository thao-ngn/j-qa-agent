# Tài khoản và xác thực

## Mục lục

- [Trang My Account](#trang-my-account)
- [Form đăng nhập](#form-đăng-nhập)
- [Form đăng ký](#form-đăng-ký)
- [Quên mật khẩu](#quên-mật-khẩu)
- [Sau khi đăng nhập](#sau-khi-đăng-nhập)
- [Ghi chú kiểm thử](#ghi-chú-kiểm-thử)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Trang My Account

- URL: https://e-commerce-dev.hoctest.com/my-account/ (trang id 8).
- Khi chưa đăng nhập, trang hiển thị đồng thời 2 form **Login** và **Register** (bố cục 2 cột của WooCommerce).
- Không thấy captcha, 2FA hay đăng nhập mạng xã hội; nhãn bắt buộc ghi `* Required`.

## Form đăng nhập

| Thành phần | Loại | Ghi chú |
| --- | --- | --- |
| `Username or email address` | text, bắt buộc | Nhãn có `* Required` |
| `Password` | password, bắt buộc | Nhãn có `* Required` |
| `Remember me` | checkbox | Không bắt buộc |
| `Log in` | submit button | Gửi form đăng nhập |
| `Lost your password?` | link | Tới `/my-account/lost-password/` |

- Luồng đăng nhập dùng cookie WordPress + nonce WooCommerce (`woocommerce-login-nonce`).
- Chưa xác nhận được thông báo lỗi khi sai mật khẩu (không có tài khoản test).

## Form đăng ký

- Trường duy nhất: `Email address * Required`.
- Ghi chú dưới trường: `A link to set a new password will be sent to your email address.`
- Có đoạn privacy và link `privacy policy` trỏ tới `https://e-commerce-dev.hoctest.com/?page_id=3`.
- Nút `Register`. Không có trường mật khẩu — mật khẩu do hệ thống gửi qua email.

## Quên mật khẩu

- URL: https://e-commerce-dev.hoctest.com/my-account/lost-password/ (trả 200).
- Text: `Lost your password? Please enter your username or email address. You will receive a link to create a new password via email.`
- Trường `Username or email *`, nút `Reset password`.

## Sau khi đăng nhập

- Endpoint con trả 200: `/my-account/orders/`, `/downloads/`, `/edit-address/`, `/edit-account/`, `/customer-logout/`.
- Chưa đăng nhập: `/my-account/orders/` hiện form Login; `/customer-logout/` chuyển về `/my-account/`.
- Nội dung dashboard và đơn hàng chưa khảo sát vì chưa có tài khoản test.

## Ghi chú kiểm thử

- Cần tài khoản customer + email thuộc quyền team để test login, logout, quên mật khẩu, đăng ký.
- Case validate: bỏ trống email/username, email sai định dạng, email đã tồn tại, sai mật khẩu.

## Tài liệu liên quan

- [cart-checkout.md](cart-checkout.md) — ảnh hưởng của đăng nhập tới checkout
- [api-reference.md](api-reference.md) — REST API đăng nhập mô phỏng `hoctest-pg/v1/login`
- [site-overview.md](site-overview.md) — vị trí menu My Account
