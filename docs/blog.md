# Blog

## Mục lục

- [Danh sách bài viết](#danh-sách-bài-viết)
- [Bài viết chi tiết](#bài-viết-chi-tiết)
- [Tag, danh mục, tác giả](#tag-danh-mục-tác-giả)
- [Tìm kiếm và feed](#tìm-kiếm-và-feed)
- [Bình luận](#bình-luận)
- [Ghi chú kiểm thử](#ghi-chú-kiểm-thử)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Danh sách bài viết

- URL: https://e-commerce-dev.hoctest.com/blog/ (trang id 63, `page_for_posts = 63`).
- Tiêu đề trang `h1.page-title` = `Blog`; title tab `Blog – E-Commerce (DEV)`.
- Có 7 bài viết, tất cả cùng ngày hiển thị `November 20, 2026`; không thấy phân trang.
- Mỗi item gồm: ngày, tiêu đề (link), đoạn tóm tắt ngắn; không hiển thị tác giả, tag, danh mục.
- Lưới 3 cột (`col-lg-4`), `main#primary` có class `no-sidebar`; không có sidebar, bộ lọc hay breadcrumb.
- Không phân trang vì chỉ 7 bài: không có `.page-numbers`; `/blog/page/2/` trả 404.
- `/blog` (thiếu dấu `/`) trả 301 về `/blog/`.

| # | Tiêu đề | Đường dẫn |
| --- | --- | --- |
| 1 | BDD là gì? Viết test case bằng Gherkin cho dân QA | /bdd-la-gi-viet-test-case-bang-gherkin/ |
| 2 | Cách viết bug report chuẩn mà Developer không thể cãi | /cach-viet-bug-report-chuan/ |
| 3 | Smoke test, Sanity test và Regression test: khác nhau thế nào? | /smoke-sanity-regression-test-khac-nhau/ |
| 4 | Playwright cho QA: viết automation test đầu tiên trong 15 phút | /playwright-cho-qa-viet-test-dau-tien/ |
| 5 | API Testing là gì? Checklist kiểm thử API từ A đến Z | /api-testing-la-gi-checklist-tu-a-den-z/ |
| 6 | 7 kỹ thuật thiết kế test case kinh điển mọi Tester phải biết | /ky-thuat-thiet-ke-test-case-kinh-dien/ |
| 7 | ISTQB là gì? Lộ trình chứng chỉ cho Tester mới bắt đầu | /istqb-la-gi-lo-trinh-chung-chi-cho-tester/ |

## Bài viết chi tiết

- Dạng URL: `https://e-commerce-dev.hoctest.com/{post-slug}/` (không có tiền tố `/blog/`).
- Thành phần: ngày `November 20, 2026`, tác giả `ecom_admin`, tiêu đề `h1`, nội dung rich text
  (heading, đoạn văn, danh sách, khối code), danh sách tag dưới bài.
- Tag ví dụ ở bài BDD: `bdd cucumber gherkin playwright`.
- Điều hướng bài viết: `Previous: Cách viết bug report chuẩn mà Developer không thể cãi`
  (`rel="prev"`); bài cũ hơn sẽ có `Next`.
- Không có sidebar widget, không thấy related posts, breadcrumb hay nút share.
- Tác giả `ecom_admin` là link tới `/author/ecom_admin/` (HTTP 200, 7 bài).
- Bài BDD có 5 heading `h2`: BDD là gì?, Cú pháp Gherkin cơ bản, Quy tắc Given – When – Then,
  BDD có bắt buộc automation không?, Cạm bẫy thường gặp; có khối code (`pre`/`code`).
- `/?p={id}` (ví dụ `/?p=1226`) trả 301 về permalink slug; slug không tồn tại trả 404.

## Tag, danh mục, tác giả

| Loại | URL | Kết quả quan sát |
| --- | --- | --- |
| Tag | `/tag/{slug}/` | 200; title `{slug} – E-Commerce (DEV)`; `/tag/bdd/` 1 bài (1232), `/tag/playwright/` 2 bài (1232, 1229) |
| Tag không tồn tại | `/tag/khong-ton-tai-xyz/` | 404 |
| Danh mục | `/category/{slug}/` | `kien-thuc-qa` 7 bài, `automation` 3 bài (1232, 1229, 1228), `chung-chi` 1 bài (1226) |
| Danh mục không tồn tại | `/category/khong-ton-tai/` | 404 |
| Tác giả | `/author/ecom_admin/` | 200, 7 bài |

- Trang tag, danh mục, tác giả dùng chung layout card với `/blog/`.
- Theo `GET /wp-json/wp/v2/tags`: có 21 tag, `playwright` 2 bài, các tag còn lại 1 bài.
- Theo `GET /wp-json/wp/v2/categories`: `automation` count 3, `chung-chi` 1, `kien-thuc-qa` 7, `uncategorized` 0.

## Tìm kiếm và feed

- Ô search ở header có hidden `post_type=product` → gõ `BDD` chỉ ra sản phẩm, không ra bài blog;
  `/?s=BDD&post_type=product` trả 302 tới `/product/playwright-typescript-bdd-tieng-viet/`.
- `/?s=BDD` (bỏ `post_type`) trả cả bài viết và sản phẩm; tiêu đề `Search Results for: BDD`.
- `/?s=zzzqqqxyz` → `Nothing Found` và `Sorry, but nothing matched your search terms...`.
- `/feed/` trả 200, RSS có 7 `<item>` khớp 7 bài viết.

## Bình luận

- Form bình luận ở cuối bài: `Comment *` (textarea), `Name *`, `Email *`, `Website`,
  checkbox `Save my name, email, and website in this browser for the next time I comment.`,
  nút `Post Comment` (`name="submit"`, `id="submit"`).
- Text bắt buộc: `Your email address will not be published. Required fields are marked *`.
- Chưa thấy bình luận nào hiển thị trên bài đã khảo sát.
- Cả 7 bài có `comment_status = open` (REST `wp/v2/posts`).
- `GET /wp-json/wp/v2/comments` trả 200 — dùng để kiểm chứng sau khi gửi bình luận.

## Ghi chú kiểm thử

- Kiểm tra: số lượng bài, ngày/tác giả hiển thị, link tiêu đề đúng slug, điều hướng prev/next,
  tag/danh mục, tìm kiếm, gửi bình luận khi thiếu trường bắt buộc, bình luận chờ duyệt
  (chưa xác minh cấu hình).
- Đã khảo sát lại phần tag, danh mục, tác giả, tìm kiếm, feed ngày 21/12/2026 bằng curl.
- Test case module Blog: [../testcases/blog-tc.md](../testcases/blog-tc.md) (56 TC).
- Bài viết nhắc tới mã giảm giá `HOCTEST_JUN`, `HOCTEST_JAN` chỉ là ví dụ minh hoạ
  (không tồn tại trên site — xem [cart-checkout.md](cart-checkout.md)).

## Tài liệu liên quan

- [site-overview.md](site-overview.md) — menu Blog và cấu trúc trang
- [api-reference.md](api-reference.md) — `GET /wp-json/wp/v2/posts`, `categories`, `tags`, `comments`
- [cart-checkout.md](cart-checkout.md) — coupon nhắc trong bài viết
- [quy-tac-tc.md](quy-tac-tc.md) — quy ước viết test case
- [../testcases/blog-tc.md](../testcases/blog-tc.md) — test case module Blog
