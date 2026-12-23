# AGENTS.md — E-Commerce QA (hoctest.com)

Repo tài liệu đặc tả website e-commerce WordPress 7.2 + WooCommerce 11.2.3 (theme Botiga) ở môi trường Dev,
dùng làm đầu vào để viết test case và automation. Agent phải đọc toàn bộ file này trước khi thực hiện task.

## 1. Tài liệu tham chiếu

| Nhóm | File cần đọc |
| --- | --- |
| Tổng quan | [docs/site-overview.md](docs/site-overview.md) — stack, menu, trang, môi trường |
| Shop, sản phẩm | [docs/catalog-shop.md](docs/catalog-shop.md) · [docs/product-detail.md](docs/product-detail.md) |
| Giỏ hàng, thanh toán | [docs/cart-checkout.md](docs/cart-checkout.md) |
| Tài khoản | [docs/account-auth.md](docs/account-auth.md) |
| Blog | [docs/blog.md](docs/blog.md) |
| API, dữ liệu test | [docs/api-reference.md](docs/api-reference.md) · [docs/test-data.md](docs/test-data.md) |
| Quy ước test case | [docs/quy-tac-tc.md](docs/quy-tac-tc.md) — cột, mã TC, độ ưu tiên |
| Test case | [testcases/blog-tc.md](testcases/blog-tc.md) |
| Mục lục đầy đủ | [docs/AGENTS.md](docs/AGENTS.md) |

Đọc tài liệu liên quan trước khi thực hiện task. Không tự suy diễn quy ước dự án.

## 2. Quy trình làm việc

Luồng chuẩn: `khảo sát` → `viết test case` → `automation` → `chạy kiểm thử`.

Với mỗi task: đọc docs module → khảo sát Dev (curl/HTML/API) → cập nhật docs → viết TC theo
[quy-tac-tc.md](docs/quy-tac-tc.md) → automation khi đã có code.

## 3. Quy tắc bắt buộc

### 3.1. Bảo mật và môi trường
- Không ghi secret, token, tài khoản hay dữ liệu khách hàng thật vào code, tài liệu, log hay commit.
- Mặc định làm trên môi trường Dev; Production chỉ đọc — URL xem [site-overview.md](docs/site-overview.md).
- Không tạo, sửa hoặc xoá dữ liệu trên Production.
- Dữ liệu test tạo trên Dev phải có tiền tố `[QA TEST]` và được dọn sau khi chạy.

### 3.2. Kỹ thuật và kiểm thử
- Mọi thay đổi hành vi phải kèm kiểm thử; chạy kiểm thử liên quan trước khi kết thúc task.
- Số liệu trong tài liệu/TC phải khảo sát thật trên Dev (status code, selector, số lượng); không suy đoán.
- Phần chưa kiểm chứng được ghi rõ `chưa xác minh` kèm cách kiểm chứng.
- Chỉ dùng công cụ/thư viện đã có trong repo; khi thêm code hoặc thư viện mới phải cập nhật cấu trúc
  dự án và lệnh build/test vào file này.
- Giữ thay đổi nhỏ, tập trung; ưu tiên tái sử dụng code và pattern có sẵn.

### 3.3. Tài liệu
- Viết bằng tiếng Việt, ngắn gọn, dễ hiểu; dùng gạch đầu dòng hoặc bảng.
- Mỗi file có mục lục, link tới tài liệu liên quan và module tương ứng.
- Không lặp thông tin giữa các file: AGENTS.md chỉ liệt kê file cần đọc, chi tiết nằm trong `docs/`.
- Cập nhật tài liệu khi thay đổi API, luồng thanh toán, giỏ hàng hoặc cấu hình.
- Có kiến thức mới (tính năng, luồng, dữ liệu, API...): hỏi người dùng trước khi cập nhật hoặc tạo tài liệu.
- Người dùng không đồng ý hoặc phải làm lại: tự xem cần bổ sung gì vào `docs/` và đề xuất để lần sau không sai.
- Test case đặt tại `testcases/{module}-tc.md`, viết theo [quy-tac-tc.md](docs/quy-tac-tc.md).

### 3.4. Điều kiện hoàn thành
- Kiểm thử liên quan pass trên Dev (khi có code); dữ liệu trong TC khớp site Dev.
- Tài liệu và TC liên quan được cập nhật trong cùng thay đổi.
- Báo cáo kết quả thực tế, nêu rõ blocker; không sửa assertion hay nội dung chỉ để pass.
- Không commit hoặc push khi chưa được yêu cầu; commit message ghi rõ lý do.
