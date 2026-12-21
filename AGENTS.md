# AGENTS.md

Hướng dẫn cho AI agent khi làm việc trong repo này. Đọc kỹ trước khi thay đổi mã nguồn.

## Tổng quan dự án
- Sản phẩm: website thương mại điện tử (e-commerce) của hoctest.com — WordPress 7.2, WooCommerce 11.2.3, theme Botiga.
- Chức năng chính: duyệt sản phẩm, giỏ hàng, thanh toán, quản lý đơn hàng, tài khoản khách hàng, blog.
- Repo: `j-qa-agent` — chưa có mã nguồn; đặc tả site nằm trong `docs/`, cập nhật lệnh build/test khi thêm code.

## Môi trường

| Môi trường | URL | Ghi chú |
| --- | --- | --- |
| Dev | https://e-commerce-dev.hoctest.com/ | Phát triển và kiểm thử |
| Production | https://e-commerce.hoctest.com/ | Người dùng thật, hạn chế ghi dữ liệu |

## Tài liệu và liên kết

Mục lục đầy đủ: [docs/README.md](docs/README.md)

| Module | Tài liệu | Nội dung |
| --- | --- | --- |
| Tổng quan | [docs/site-overview.md](docs/site-overview.md) | Stack, menu, trang, môi trường |
| Danh mục và Shop | [docs/catalog-shop.md](docs/catalog-shop.md) | Shop, category, tìm kiếm, sắp xếp |
| Chi tiết sản phẩm | [docs/product-detail.md](docs/product-detail.md) | PDP, tabs, số lượng, review |
| Giỏ hàng và thanh toán | [docs/cart-checkout.md](docs/cart-checkout.md) | Cart block, checkout, payment |
| Tài khoản | [docs/account-auth.md](docs/account-auth.md) | Login, register, lost password |
| Blog | [docs/blog.md](docs/blog.md) | Danh sách bài viết, bài chi tiết |
| API | [docs/api-reference.md](docs/api-reference.md) | REST: wc/store/v1, hoctest-pg/v1 |
| Dữ liệu test | [docs/test-data.md](docs/test-data.md) | 11 sản phẩm, dữ liệu mẫu |

## Nguyên tắc
- Khi viết tài liệu: ngắn gọn, dùng từ ngữ đơn giản, dễ hiểu; trình bày bằng gạch đầu dòng hoặc dạng bảng.
- Khi có kiến thức mới (tính năng, luồng, dữ liệu, API...): luôn hỏi người dùng có cần cập nhật docs hiện có hoặc tạo mới docs hay không.
- Mỗi khi chat với tôi, tôi không đồng ý, phải làm lại, hãy tự nghĩ xem cần cập nhật/thêm mới gì trong docs và đề xuất để lần sau không làm sai nữa.

## Quy ước cho AI agent
- Đọc `docs/` và README trước khi sửa code; ưu tiên tái sử dụng code và pattern có sẵn.
- Không commit secrets, token hay dữ liệu khách hàng thật.
- Không chạy thao tác ghi/xóa dữ liệu trên môi trường production; dùng dev để kiểm thử.
- Mọi thay đổi hành vi phải kèm kiểm thử và chạy kiểm thử trước khi kết thúc.
- Cập nhật tài liệu khi thay đổi API, luồng thanh toán, giỏ hàng hoặc cấu hình.
- Giữ thay đổi nhỏ, tập trung; ghi rõ lý do trong commit message.
