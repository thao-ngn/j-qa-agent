# API Reference (REST)

Khảo sát 21/12/2026 · Base `https://e-commerce-dev.hoctest.com/wp-json`

## Mục lục

- [Endpoint chính](#endpoint-chính)
- [Namespace hoctest-pg](#namespace-hoctest-pg)
- [Ghi chú kiểm thử](#ghi-chú-kiểm-thử)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Endpoint chính

| Method | Endpoint | Ghi chú |
| --- | --- | --- |
| GET | `/wc/store/v1/products` | Danh sách sản phẩm (`per_page`, `_fields`, `search`); `/products/categories` trả danh mục kèm `count` |
| GET | `/wc/store/v1/cart` | Giỏ hiện tại; header trả `Nonce`, `Cart-Token`, `Cart-Hash` |
| POST | `/wc/store/v1/cart/add-item` | Body `{"id":1475,"quantity":1}` + header `Nonce` + cookie phiên |
| POST | `/wc/store/v1/cart/apply-coupon` | Body `{"code":"HOCTEST_JUN"}` → 400 nếu mã không tồn tại |
| GET | `/wp/v2/pages`, `/wp/v2/posts` | Page: shop, cart, checkout, my-account, blog, sample-page; 7 bài blog |

## Namespace hoctest-pg

| Method | Endpoint | Kết quả quan sát được |
| --- | --- | --- |
| GET | `/hoctest-pg/v1/data?page={n}` | `{"items":[...],"total":137,"page":n}`, 10 item/trang |
| GET | `/hoctest-pg/v1/slow`, `/error` | `slow`: 200 sau ~2.3 giây; `error`: 500 `{"code":"pg_boom","message":"Simulated server error"}` |
| POST | `/hoctest-pg/v1/login` | Body rỗng → 401, `{"code":"pg_bad_login","message":"Invalid credentials"}` |
| POST | `/hoctest-pg/v1/order` | Body rỗng → 200, `{"order_id":1,"status":"created"}` (tạo dữ liệu!) |

## Ghi chú kiểm thử

- Đọc công khai không cần đăng nhập; ghi giỏ cần cookie phiên (`curl -b cj.txt`) + header `Nonce` lấy từ `GET /wc/store/v1/cart`.
- Namespace trên site: `wc/store/v1`, `wc/v3`, `wc/v2`, `wp/v2`, `hoctest-pg/v1`, `paypal/v1`, `jetpack/v4`; `GET /wc/v3/products` trả 401 → không dùng cho test công khai.
- `POST /hoctest-pg/v1/order` tạo dữ liệu mới mỗi lần gọi — tránh gọi lặp khi không cần thiết.

## Tài liệu liên quan

- [test-data.md](test-data.md) — ID sản phẩm, dữ liệu mẫu, quy ước giá cent
- [cart-checkout.md](cart-checkout.md) — luồng giỏ hàng, coupon; [account-auth.md](account-auth.md) — đăng nhập trên UI
