# Tài liệu dự án E-Commerce (hoctest.com)

Bộ tài liệu mô tả website e-commerce WordPress + WooCommerce ở môi trường dev, làm đầu vào cho việc viết test case và automation.
- Môi trường khảo sát: https://e-commerce-dev.hoctest.com/
- Ngày khảo sát: 21/12/2026
- Phương pháp: đọc HTML/JSON do site trả về (curl) và các REST API công khai

## Mục lục

- [Tài liệu dự án E-Commerce (hoctest.com)](#tài-liệu-dự-án-e-commerce-hoctestcom)
- [Mục lục](#mục-lục)
- [Danh sách tài liệu](#danh-sách-tài-liệu)
- [Quy ước](#quy-ước)
- [Liên kết nhanh](#liên-kết-nhanh)

## Danh sách tài liệu

| Module | File | Nội dung chính |
| --- | --- | --- |
| Tổng quan site | [site-overview.md](site-overview.md) | Stack, menu, các trang, môi trường |
| Danh mục và Shop | [catalog-shop.md](catalog-shop.md) | Shop, category, tìm kiếm, sắp xếp |
| Chi tiết sản phẩm | [product-detail.md](product-detail.md) | PDP, tabs, số lượng, review, related |
| Giỏ hàng và thanh toán | [cart-checkout.md](cart-checkout.md) | Cart block, checkout block, payment |
| Tài khoản | [account-auth.md](account-auth.md) | Login, register, lost password |
| Blog | [blog.md](blog.md) | Danh sách bài viết, bài chi tiết |
| API | [api-reference.md](api-reference.md) | REST: wc/store/v1, hoctest-pg/v1 |
| Dữ liệu test | [test-data.md](test-data.md) | 11 sản phẩm, danh mục, dữ liệu mẫu |
| Quy ước TC | [quy-tac-tc.md](quy-tac-tc.md) | Quy ước viết test case (cột, mã TC, độ ưu tiên) |
| Test case | [../testcases/](../testcases/) | TC theo module, hiện có [blog-tc.md](../testcases/blog-tc.md) |

## Quy ước

- Tài liệu chỉ mô tả những gì quan sát được trên môi trường dev; phần chưa kiểm chứng ghi rõ "chưa xác minh".
- Mỗi file đều có mục lục riêng và liên kết tới các tài liệu liên quan.
- Khi site thay đổi, cập nhật file tương ứng và ngày khảo sát ở đầu tài liệu.
- Không lưu thông tin đăng nhập, token hay dữ liệu khách hàng thật vào tài liệu.

## Liên kết nhanh

- Website dev: https://e-commerce-dev.hoctest.com/
- Website production: https://e-commerce.hoctest.com/
- Quy tắc bắt buộc cho AI agent: [../AGENTS.md](../AGENTS.md)
- Quy ước viết test case: [quy-tac-tc.md](quy-tac-tc.md)
- Test case hiện có: [../testcases/blog-tc.md](../testcases/blog-tc.md)
