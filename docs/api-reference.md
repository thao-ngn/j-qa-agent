# API Reference (REST)

## Mục lục

- [Base URL và namespace](#base-url-và-namespace)
- [Xác thực](#xác-thực)
- [Endpoint](#endpoint)
- [Namespace hoctest-pg](#namespace-hoctest-pg)
- [Lưu ý](#lưu-ý)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Base URL và namespace

- Base: `https://e-commerce-dev.hoctest.com/wp-json`
- Namespace (từ `GET /wp-json/`): `wc/store/v1`, `wc/v3`, `wc/v2`, `wp/v2`, `hoctest-pg/v1`, `paypal/v1`, `jetpack/v4`.
- `GET /wp-json/wc/v3/products` trả `401` (cần consumer key/secret) → không dùng cho test công khai.

## Xác thực

- Endpoint đọc gọi được không cần đăng nhập; ghi giỏ qua Store API cần cookie phiên + header `Nonce`.
- `GET /wp-json/wc/store/v1/cart` trả `Nonce`, `Cart-Token`, `Cart-Hash` trong response header.
- Ví dụ thêm hàng: `curl -b cj.txt -H "Nonce: <nonce>" -H "Content-Type: application/json" -d '{"id":1475,"quantity":1}' .../wc/store/v1/cart/add-item`

## Endpoint

| Method | Endpoint | Mô tả |
| --- | --- | --- |
| GET | `/wc/store/v1/products` | Danh sách sản phẩm (hỗ trợ `per_page`, `_fields`, `search`) |
| GET | `/wc/store/v1/products/categories` | Danh mục kèm `count` |
| GET | `/wc/store/v1/cart` | Giỏ hiện tại, kèm header nonce/cart token |
| POST | `/wc/store/v1/cart/add-item` | Body `{"id":1475,"quantity":1}` + header `Nonce` |
| POST | `/wc/store/v1/cart/apply-coupon` | Body `{"code":"HOCTEST_JUN"}` → 400 nếu mã không tồn tại |
| GET | `/wp/v2/pages?per_page=30&_fields=slug,link` | Page: shop, cart, checkout, my-account, blog, sample-page |
| GET | `/wp/v2/posts?per_page=20&_fields=slug,link` | 7 bài viết blog |

## Namespace hoctest-pg

| Method | Endpoint | Kết quả quan sát được |
| --- | --- | --- |
| GET | `/hoctest-pg/v1/data?page={n}` | `{"items":[...],"total":137,"page":n}`, 10 item/trang |
| GET | `/hoctest-pg/v1/slow` | Trả 200 sau ~2.3 giây |
| GET | `/hoctest-pg/v1/error` | Trả 500: `{"code":"pg_boom","message":"Simulated server error"}` |
| POST | `/hoctest-pg/v1/login` | Body rỗng → 401, `{"code":"pg_bad_login","message":"Invalid credentials"}` |
| POST | `/hoctest-pg/v1/order` | Body rỗng → 200, `{"order_id":1,"status":"created"}` (tạo dữ liệu!) |

## Lưu ý

- `POST /hoctest-pg/v1/order` tạo dữ liệu mới mỗi lần gọi — tránh gọi lặp khi không cần thiết.
- Giá trong Store API là số nguyên theo cent (`8500` = `$85.00`), `currency_minor_unit = 2`.

## Tài liệu liên quan

- [test-data.md](test-data.md) — ID sản phẩm, dữ liệu mẫu
- [cart-checkout.md](cart-checkout.md) — luồng giỏ hàng và coupon
- [account-auth.md](account-auth.md) — đăng nhập trên UI
