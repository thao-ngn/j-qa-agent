# Chi tiết sản phẩm (PDP)

## Mục lục

- [URL](#url)
- [Thành phần trang](#thành-phần-trang)
- [Khu vực mua hàng](#khu-vực-mua-hàng)
- [Tab mô tả và review](#tab-mô-tả-và-review)
- [Sản phẩm liên quan](#sản-phẩm-liên-quan)
- [Ghi chú kiểm thử](#ghi-chú-kiểm-thử)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## URL

- Dạng: `https://e-commerce-dev.hoctest.com/product/{slug}/`
- Ví dụ khảo sát: https://e-commerce-dev.hoctest.com/product/istqb-foundation-tieng-viet/
- Toàn bộ slug sản phẩm xem tại [test-data.md](test-data.md).

## Thành phần trang

- Breadcrumb: `Home / {tên danh mục}` (ví dụ `Home / Chứng chỉ`).
- Ảnh sản phẩm (plugin/slider `botiga-gallery`), sản phẩm không có ảnh sẽ dùng placeholder.
- Tiêu đề sản phẩm (`h1`), badge `Sale!` nếu đang giảm giá.
- Giá: giá gốc gạch ngang + giá hiện tại, ví dụ `$ 24.00` → `$ 11.00`.
- Meta: `SKU: COURSE-01`, `Category: Chứng chỉ`.
- Không có dropdown biến thể: tất cả sản phẩm thuộc loại `simple` (kiểm tra qua Store API).

## Khu vực mua hàng

- Ô số lượng `input.qty` kèm 2 nút có aria-label `Decrease product quantity.` và `Increase product quantity.`.
- Nút `Add to cart` (form POST của WooCommerce, không phải AJAX ở PDP).
- Thông báo sau khi thêm: WooCommerce hiển thị notice `has been added to your cart.` (text chuẩn, chưa xác minh trên PDP này).

## Tab mô tả và review

- Tab `Description` và `Reviews (0)` (số trong ngoặc là số review hiện có).
- Nội dung Description là rich text (tiêu đề, đoạn văn, link ngoài như "Khoá học gốc: Udemy").
- Form review: chọn `Your rating *` (Rate…, Perfect, Good, Average, Not that bad, Very poor),
  `Your review *`, `Name *`, `Email *`, checkbox lưu thông tin, link `Cancel reply`, nút gửi review.
- Chưa có review nào trên cả 11 sản phẩm (`review_count = 0`, `average_rating = 0`).

## Sản phẩm liên quan

- Khối `Related products` hiển thị 3 sản phẩm cùng danh mục, cùng cấu trúc product card
  (xem [catalog-shop.md](catalog-shop.md)).

## Ghi chú kiểm thử

- Kiểm tra giá sale = `prices.price`, giá gốc = `prices.regular_price` (đơn vị cent trong API).
- Nên test: tăng/giảm số lượng, thêm số lượng lớn, thêm khi chưa đăng nhập, sau khi thêm kiểm tra
  badge giỏ hàng ở header tăng lên.
- Sản phẩm id 1475 (TienThanh_K25) không có ảnh → dùng placeholder, phù hợp test trường hợp thiếu ảnh.

## Tài liệu liên quan

- [catalog-shop.md](catalog-shop.md) — danh sách và product card
- [cart-checkout.md](cart-checkout.md) — luồng thêm vào giỏ và thanh toán
- [test-data.md](test-data.md) — SKU, giá, danh mục của 11 sản phẩm
