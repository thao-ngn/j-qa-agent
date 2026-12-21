# Giỏ hàng và thanh toán

## Mục lục

- [Giỏ hàng](#giỏ-hàng)
- [Thêm sản phẩm vào giỏ](#thêm-sản-phẩm-vào-giỏ)
- [Coupon](#coupon)
- [Checkout](#checkout)
- [Phương thức thanh toán](#phương-thức-thanh-toán)
- [Chưa xác minh](#chưa-xác-minh)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Giỏ hàng

- URL: https://e-commerce-dev.hoctest.com/cart/ (trang id 6), dùng WooCommerce **Cart block** (JS + Store API).
- Giỏ rỗng: text `Your cart is currently empty!`, nút `Browse store`, kèm khối `New in store` (4 sản phẩm).
- Giỏ có hàng: header `1 Your Cart`, dòng hàng có key hash + nút tăng/giảm; `minimum = 1`, `maximum = 9999`, `multiple_of = 1`.
- Hàng ảo: `needs_shipping = false`, `total_shipping = null`; tiền USD, thuế = 0, giá theo cent (`8500` = $85.00).

## Thêm sản phẩm vào giỏ

| Cách | Cách hoạt động | Ghi chú kiểm thử |
| --- | --- | --- |
| Nút trên product card | AJAX tới `/?wc-ajax=...` (`add_to_cart_button ajax_add_to_cart`) | `cart_redirect_after_add = no` |
| Nút trên PDP | Form POST `/product/{slug}/` với `add-to-cart={id}`, `quantity` | Kiểm tra notice và badge giỏ |
| URL `?add-to-cart={id}` | Thêm rồi redirect | curl không giữ session → giỏ vẫn rỗng |
| Store API `POST /wc/store/v1/cart/add-item` | Body `{"id":1475,"quantity":1}` + header `Nonce` | Đã xác nhận 200, giỏ có 1 item |

- Lấy `Nonce`, `Cart-Token`, `Cart-Hash` từ response header của `GET /wp-json/wc/store/v1/cart`; request mẫu xem [api-reference.md](api-reference.md).

## Coupon

- Áp mã qua `POST /wp-json/wc/store/v1/cart/apply-coupon` với body `{"code":"..."}`.
- Hai mã trong ví dụ blog (`HOCTEST_JUN`, `HOCTEST_JAN`) trả 400 `cannot be applied because it does not exist`; chưa có mã hợp lệ nào trên dev.

## Checkout

- URL: https://e-commerce-dev.hoctest.com/checkout/ (trang id 7), WooCommerce **Checkout block**.
- Giỏ rỗng → `GET /checkout/` trả `302` về `/cart/`; giỏ có hàng → `200` nhưng form render phía client bằng JS.
- Trường địa chỉ (schema Store API): `first_name`, `last_name`, `company`, `address_1`, `address_2`, `city`, `state`, `postcode`, `country`, `email`, `phone`; mặc định `country = US`, `state = CA`.
- Điều kiện thanh toán: `needs_payment = true`, `payment_requirements = ["products"]`.

## Phương thức thanh toán

| Gateway | ID | Ghi chú |
| --- | --- | --- |
| PayPal | `ppcp-gateway` | Plugin WooCommerce PayPal Payments, có trong HTML checkout |
| Direct bank transfer | `bacs` | Chuyển khoản ngân hàng |
| Cash on delivery | `cod` | Thanh toán khi nhận hàng |

## Chưa xác minh

- Có cho phép khách (guest) đặt hàng hay bắt buộc đăng nhập.
- Trường bắt buộc, thông báo validate, phí vận chuyển, luồng tạo đơn thành công, trạng thái đơn sau khi đặt.

## Tài liệu liên quan

- [product-detail.md](product-detail.md) — nút thêm vào giỏ ở PDP
- [api-reference.md](api-reference.md) — endpoint giỏ hàng, coupon
- [account-auth.md](account-auth.md) — đăng nhập trước khi thanh toán
