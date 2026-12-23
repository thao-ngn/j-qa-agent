# Tổng quan site E-Commerce (DEV)

## Mục lục

- [Thông tin nền tảng](#thông-tin-nền-tảng)
- [Môi trường](#môi-trường)
- [Menu chính](#menu-chính)
- [Các trang chính](#các-trang-chính)
- [Header và footer](#header-và-footer)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Thông tin nền tảng

- WordPress 7.2, WooCommerce 11.2.3 (từ `wcSettings` ở trang cart/checkout); theme Botiga, plugin WooCommerce + WooCommerce PayPal Payments.
- Site name: "E-Commerce (DEV)"; tagline: "Khoá học QA & Testing"; múi giờ GMT+0; giao diện en_US.
- Tiền tệ USD, hiển thị `$ 24.00` (dấu `.` thập phân, `,` hàng nghìn).
- Có REST namespace riêng `hoctest-pg/v1` cho dữ liệu luyện tập (xem [api-reference.md](api-reference.md)).

## Môi trường

| Môi trường | URL | Ghi chú |
| --- | --- | --- |
| Dev | https://e-commerce-dev.hoctest.com/ | Môi trường khảo sát và kiểm thử |
| Production | https://e-commerce.hoctest.com/ | Chưa khảo sát trong bộ tài liệu này |

## Menu chính

| Menu | URL |
| --- | --- |
| Shop | https://e-commerce-dev.hoctest.com/ |
| Blog | https://e-commerce-dev.hoctest.com/blog/ |
| Chứng chỉ | https://e-commerce-dev.hoctest.com/product-category/chung-chi/ |
| Playwright | https://e-commerce-dev.hoctest.com/product-category/playwright/ |
| Công cụ | https://e-commerce-dev.hoctest.com/product-category/cong-cu/ |
| My Account | https://e-commerce-dev.hoctest.com/my-account/ |

## Các trang chính

| Trang | URL | ID | Ghi chú |
| --- | --- | --- | --- |
| Shop (trang chủ) | / | 5 | `page_on_front = 5`, shop là trang chủ |
| Blog | /blog/ | 63 | `page_for_posts = 63` |
| Cart | /cart/ | 6 | WooCommerce Cart block |
| Checkout | /checkout/ | 7 | WooCommerce Checkout block |
| My Account | /my-account/ | 8 | Login / Register |
| Lost password | /my-account/lost-password/ | - | Form gửi lại mật khẩu |
| Sample page | /sample-page/ | - | Trang mặc định WordPress |

- URL trả 404: `/about/`, `/contact/`, `/privacy-policy/`, `/terms/`; link `privacy policy` ở form Register trỏ tới `/?page_id=3`.

## Header và footer

- Header: logo, menu ngang, giỏ hàng hiển thị `0 Your Cart` (số lượng item), ô search `input name="s"` với nhãn "Search for:".
- Footer: chỉ có dòng `© 2026 E-Commerce (DEV). Proudly powered by Botiga`; không có menu footer, không có newsletter.

## Tài liệu liên quan

- [AGENTS.md](AGENTS.md) — mục lục toàn bộ tài liệu
- [catalog-shop.md](catalog-shop.md) và [product-detail.md](product-detail.md) — danh mục, sản phẩm
- [cart-checkout.md](cart-checkout.md) và [api-reference.md](api-reference.md) — giỏ hàng, checkout, REST API
