# Danh mục và Shop

## Mục lục

- [URL và tham số](#url-và-tham-số)
- [Danh mục sản phẩm](#danh-mục-sản-phẩm)
- [Sắp xếp](#sắp-xếp)
- [Product card](#product-card)
- [Tìm kiếm](#tìm-kiếm)
- [Quan sát khác](#quan-sát-khác)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## URL và tham số

| Trang | URL |
| --- | --- |
| Shop (trang chủ và alias) | https://e-commerce-dev.hoctest.com/ · https://e-commerce-dev.hoctest.com/shop/ |
| Danh mục | https://e-commerce-dev.hoctest.com/product-category/{slug}/ |
| Tìm kiếm sản phẩm | https://e-commerce-dev.hoctest.com/?s={keyword}&post_type=product |
| Sắp xếp | thêm `&orderby={key}` (xem mục Sắp xếp) |

## Danh mục sản phẩm

| Danh mục | Slug | Số sản phẩm | Text hiển thị |
| --- | --- | --- | --- |
| Chứng chỉ | `chung-chi` | 6 | Showing all 6 results |
| Playwright | `playwright` | 3 | Showing all 3 results |
| Công cụ | `cong-cu` | 1 | Showing the single result |

- Ngoài ra còn 1 sản phẩm (id 1475) chưa thuộc danh mục nào; tổng cộng 11 sản phẩm.

## Sắp xếp

- Control `select name="orderby"` (aria-label `Shop order`) với các option: `Default sorting`, `Sort by popularity`, `Sort by average rating`, `Sort by latest`, `Sort by price: low to high`, `Sort by price: high to low`; trang search có thêm `Relevance`.
- Đã kiểm chứng bằng `?orderby=`: `popularity` → FullStack Automation QA; `rating` và `date` → TienThanh_K25; `price` → ISTQB Foundation Tiếng Việt; `price-desc` → TienThanh_K25.

## Product card

- Ảnh 420x420 trong `.woocommerce-LoopProduct-link`; sản phẩm không có ảnh dùng `/wp-content/uploads/woocommerce-placeholder.webp` (alt "Placeholder").
- Badge `Sale!` (`.onsale`); tiêu đề `.woocommerce-loop-product__title` nằm trong `.botiga-wc-loop-product__title`.
- Giá: `<del>` giá gốc + `<ins>` giá sale, kèm text ẩn cho screen reader `Original price was: $24.00.` / `Current price is: $11.00.`; hiển thị `$ 24.00` rồi `$ 11.00`.
- Nút `Add to cart` (`.add_to_cart_button.ajax_add_to_cart`) — thêm vào giỏ bằng AJAX.

## Tìm kiếm

- `?s=playwright&post_type=product` → 4 kết quả, có thêm option sắp xếp `Relevance`.
- Không khớp: tiêu đề `Search results: “zzzqqqxyz”` và text `No products were found matching your selection.`
- Ô search ở header: `input name="s"`, nhãn "Search for:", submit cùng trang hiện tại.

## Quan sát khác

- 11 sản phẩm hiển thị trên 1 trang, không thấy phân trang hay sidebar filter; tất cả đều là `simple`.
- Không có widget lọc giá/thuộc tính; repo chưa có test nên khi viết automation dùng selector ở mục Product card.

## Tài liệu liên quan

- [site-overview.md](site-overview.md) — menu, trang, môi trường
- [product-detail.md](product-detail.md) — chi tiết sản phẩm; [test-data.md](test-data.md) — ID, SKU, giá
- [api-reference.md](api-reference.md) — lấy danh sách sản phẩm qua REST API
