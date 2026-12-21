# Dữ liệu test

## Mục lục

- [Sản phẩm](#sản-phẩm)
- [Danh mục](#danh-mục)
- [Dữ liệu API luyện tập](#dữ-liệu-api-luyện-tập)
- [Coupon và tài khoản](#coupon-và-tài-khoản)
- [Quy ước giá](#quy-ước-giá)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Sản phẩm

Nguồn: `GET /wp-json/wc/store/v1/products?per_page=20` trên môi trường dev, khảo sát ngày 21/12/2026.

| ID | SKU | Tên | Giá gốc | Giá sale | Danh mục |
| --- | --- | --- | --- | --- | --- |
| 1207 | COURSE-01 | ISTQB Foundation Tiếng Việt | $24.00 | $11.00 | Chứng chỉ |
| 1209 | COURSE-02 | ISTQB Testing with Generative AI (CT-GenAI) tiếng Việt | $24.00 | $11.00 | Chứng chỉ |
| 1211 | COURSE-03 | ISTQB Certified Tester AI Testing Tiếng Việt | $24.00 | $12.00 | Chứng chỉ |
| 1213 | COURSE-04 | ISTQB Certified Tester Finance Testing (CT-FT) Tiếng Việt | $16.00 | $11.00 | Chứng chỉ |
| 1215 | COURSE-05 | ISTQB Test Automation Engineer (CTAL-TAE) Tiếng Việt | $24.00 | $11.00 | Chứng chỉ |
| 1217 | COURSE-06 | ISTQB Test Manager | $24.00 | $11.00 | Chứng chỉ |
| 1219 | COURSE-07 | API automation Testing với Playwright TypeScript | $24.00 | $11.00 | Playwright |
| 1221 | COURSE-08 | Regular Expression cho Tester tiếng Việt | $16.00 | $11.00 | Công cụ |
| 1223 | COURSE-09 | FullStack Automation QA với Playwright Typescript | $100.00 | $70.00 | Playwright |
| 1225 | COURSE-10 | Playwright TypeScript BDD tiếng Việt | $16.00 | $11.00 | Playwright |
| 1475 | (trống) | TienThanh_K25: Full-stack Automation QA với Playwright TypeScript | $100.00 | $85.00 | (không có) |

- Tất cả sản phẩm: `type = simple`, `is_in_stock = true`, `review_count = 0`, `average_rating = 0`; riêng id 1475 không có SKU và không có ảnh.

## Danh mục

- `chung-chi` (Chứng chỉ): 6 sản phẩm; `playwright` (Playwright): 3; `cong-cu` (Công cụ): 1.
- 1 sản phẩm (id 1475) chưa thuộc danh mục nào.

## Dữ liệu API luyện tập

- `GET /wp-json/hoctest-pg/v1/data?page={n}` → `{"items":[...],"total":137,"page":n}`, 10 item mỗi trang.
- Item dạng `{"id":1,"name":"Item 1","price":12,"stock":13}`; `price` bắt đầu từ 12 và tăng dần 7.
- `stock` lặp theo chu kỳ 10 giá trị: 13, 26, 39, 2, 15, 28, 41, 4, 17, 30.
- `GET /hoctest-pg/v1/slow` phản hồi sau ~2.3 giây; `GET /hoctest-pg/v1/error` trả 500 `pg_boom`.
- `POST /hoctest-pg/v1/order` trả `order_id` tăng dần mỗi lần gọi (đã gọi 1 lần, nhận `order_id = 1`).

## Coupon và tài khoản

- Mã `HOCTEST_JUN` và `HOCTEST_JAN` trong bài blog không tồn tại trên dev (API trả 400).
- Chưa có mã giảm giá hợp lệ hay tài khoản test (customer/admin) nào được ghi lại trong tài liệu này.

## Quy ước giá

- Store API trả giá theo cent (`"price":"8500"` = `$85.00`, `currency_minor_unit = 2`); UI hiển thị `$ 85.00` và gạch ngang giá gốc khi đang sale.

## Tài liệu liên quan

- [api-reference.md](api-reference.md) — chi tiết endpoint và request mẫu
- [catalog-shop.md](catalog-shop.md) — cách hiển thị danh sách sản phẩm
- [product-detail.md](product-detail.md) — chi tiết từng sản phẩm
