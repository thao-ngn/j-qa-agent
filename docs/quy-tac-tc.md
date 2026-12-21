# Quy ước viết test case

## Mục lục

- [Vị trí và đặt tên file](#vị-trí-và-đặt-tên-file)
- [Cấu trúc file TC](#cấu-trúc-file-tc)
- [Quy ước cột](#quy-ước-cột)
- [Mã TC](#mã-tc)
- [Độ ưu tiên](#độ-ưu-tiên)
- [Loại TC](#loại-tc)
- [Quy tắc viết](#quy-tắc-viết)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Vị trí và đặt tên file

- Thư mục `testcases/`, mỗi module một file.
- Tên file: `{module}-tc.md` (ví dụ [../testcases/blog-tc.md](../testcases/blog-tc.md)).
- Mỗi file TC link tới tài liệu module tương ứng trong `docs/`.

## Cấu trúc file TC

| Phần | Nội dung |
| --- | --- |
| Mục lục | Link tới từng phần |
| Thông tin chung | Module, môi trường, nguồn, tổng số TC |
| Quy ước | Giải thích cột và cách đọc |
| Dữ liệu test | ID, slug, danh mục, tag... dùng cho các TC |
| Nhóm TC | Mỗi nhóm chức năng một bảng riêng |
| Chưa xác minh / cần bổ sung | Phần chưa kiểm chứng được và cách xử lý |
| Tài liệu liên quan | Link docs và TC khác |

## Quy ước cột

| Cột | Nội dung |
| --- | --- |
| ID | Mã TC, không trùng trong toàn bộ file |
| Tiêu đề | Ngắn, mô tả hành vi được kiểm tra |
| P | Độ ưu tiên P1/P2/P3 |
| Loại | UI, Chức năng, Validate, Điều hướng, Bảo mật, API... |
| Điều kiện trước | Trạng thái cần có trước khi chạy (đăng nhập, trang, dữ liệu) |
| Bước | Đánh số `1.`, `2.`... ngăn cách bằng `<br>` |
| Kết quả mong đợi | Quan sát được: status code, text, URL, selector, số lượng |

## Mã TC

- Dạng `{PREFIX}-{Nhóm}{Số thứ tự}`, ví dụ `BLG-C08`.
- Prefix theo module: `BLG` = Blog.
- Nhóm (1 ký tự): `L` danh sách, `D` chi tiết, `N` điều hướng, `C` bình luận, `S` tìm kiếm, `A` API.
- Số thứ tự 2 chữ số, liên tục trong mỗi nhóm: `01`, `02`...

## Độ ưu tiên

| Mức | Ý nghĩa |
| --- | --- |
| P1 | Luồng chính, chức năng bắt buộc phải chạy được |
| P2 | Chức năng phụ, validate, thông báo lỗi |
| P3 | Giao diện, cấu hình, trường hợp ít dùng |

## Loại TC

- UI: bố cục, hiển thị, responsive.
- Chức năng: luồng thành công, thay đổi dữ liệu.
- Validate: dữ liệu thiếu, sai định dạng, giới hạn độ dài.
- Điều hướng: URL, link, redirect, 404.
- Bảo mật: XSS, quyền truy cập.
- API: REST endpoint, status code, cấu trúc JSON.

## Quy tắc viết

- Mỗi TC kiểm tra 1 điểm; kết quả mong đợi phải đo được (status code, selector, text, số lượng).
- Dùng dữ liệu thật trên dev (ID, slug, số bài); phần chưa kiểm chứng ghi vào mục
  `Chưa xác minh / cần bổ sung`.
- Ghi rõ dữ liệu tạo ra khi chạy (ví dụ tiền tố `[QA TEST]`) để dọn sau.
- Không ghi tài khoản, mật khẩu, token vào TC — dùng [test-data.md](test-data.md).
- Chạy trên dev; không ghi/xoá dữ liệu trên production.
- Khi site thay đổi: cập nhật TC và tài liệu module tương ứng.

## Tài liệu liên quan

- [README.md](README.md) — mục lục tài liệu
- [blog.md](blog.md) — đặc tả module Blog
- [../testcases/blog-tc.md](../testcases/blog-tc.md) — ví dụ TC theo quy ước này
