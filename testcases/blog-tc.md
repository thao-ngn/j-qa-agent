# Test case — Blog

## Mục lục

- [Thông tin chung](#thông-tin-chung)
- [Quy ước](#quy-ước)
- [Dữ liệu test](#dữ-liệu-test)
- [A. Danh sách bài viết (/blog/)](#a-danh-sách-bài-viết-blog)
- [B. Bài viết chi tiết](#b-bài-viết-chi-tiết)
- [C. Điều hướng, tag, danh mục](#c-điều-hướng-tag-danh-mục)
- [D. Bình luận](#d-bình-luận)
- [E. Tìm kiếm](#e-tìm-kiếm)
- [F. REST API](#f-rest-api)
- [Chưa xác minh / cần bổ sung](#chưa-xác-minh--cần-bổ-sung)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

## Thông tin chung

| Mục | Giá trị |
| --- | --- |
| Module | Blog: `/blog/`, bài viết chi tiết, tag, danh mục, bình luận |
| Môi trường | Dev — https://e-commerce-dev.hoctest.com/ (không chạy trên production) |
| Nguồn | [../docs/blog.md](../docs/blog.md) + khảo sát lại bằng curl ngày 21/12/2026 |
| Tổng số TC | 56 (L: 10, D: 10, N: 9, C: 15, S: 4, A: 8) |

## Quy ước

| Cột | Ý nghĩa |
| --- | --- |
| ID | `BLG-` + nhóm + số thứ tự: `L` danh sách, `D` chi tiết, `N` điều hướng, `C` bình luận, `S` tìm kiếm, `A` API |
| P | Độ ưu tiên: P1 = luồng chính, P2 = trung bình, P3 = thấp |
| Loại | UI, Chức năng, Validate, Điều hướng, Bảo mật, API |
| Điều kiện trước | Trạng thái cần có trước khi chạy |
| Bước | Các bước thực hiện, ngăn cách bằng `<br>` |
| Kết quả mong đợi | Điều kiện để TC pass |

- Nội dung bình luận dùng để test ghi rõ tiền tố `[QA TEST]` để dễ dọn dữ liệu.
- Các TC nhóm D có thể tạo dữ liệu thật trên dev → chỉ chạy khi cần, dọn sau khi xong.

## Dữ liệu test

| # | ID | Tiêu đề | Slug | Tag |
| --- | --- | --- | --- | --- |
| 1 | 1232 | BDD là gì? Viết test case bằng Gherkin cho dân QA | `bdd-la-gi-viet-test-case-bang-gherkin` | bdd, cucumber, gherkin, playwright |
| 2 | 1231 | Cách viết bug report chuẩn mà Developer không thể cãi | `cach-viet-bug-report-chuan` | bug-report, jira, soft-skill |
| 3 | 1230 | Smoke test, Sanity test và Regression test: khác nhau thế nào? | `smoke-sanity-regression-test-khac-nhau` | fundamentals, regression-test, smoke-test |
| 4 | 1229 | Playwright cho QA: viết automation test đầu tiên trong 15 phút | `playwright-cho-qa-viet-test-dau-tien` | automation, playwright, typescript |
| 5 | 1228 | API Testing là gì? Checklist kiểm thử API từ A đến Z | `api-testing-la-gi-checklist-tu-a-den-z` | api-testing, checklist, rest-api |
| 6 | 1227 | 7 kỹ thuật thiết kế test case kinh điển mọi Tester phải biết | `ky-thuat-thiet-ke-test-case-kinh-dien` | black-box, test-case, test-design |
| 7 | 1226 | ISTQB là gì? Lộ trình chứng chỉ cho Tester mới bắt đầu | `istqb-la-gi-lo-trinh-chung-chi-cho-tester` | certification, istqb, manual-testing |

- Thứ tự trên `/blog/`: mới → cũ (1232 → 1226). Tất cả hiển thị ngày `November 20, 2026`, tác giả `ecom_admin`.
- Danh mục bài viết: `kien-thuc-qa` (7 bài), `automation` (1232, 1229, 1228), `chung-chi` (1226).
- Permalink bài viết không có tiền tố `/blog/`: `https://e-commerce-dev.hoctest.com/{slug}/`.

## A. Danh sách bài viết (/blog/)

| ID | Tiêu đề | P | Loại | Điều kiện trước | Bước | Kết quả mong đợi |
| --- | --- | --- | --- | --- | --- | --- |
| BLG-L01 | Mở trang Blog từ menu chính | P1 | Điều hướng | Không đăng nhập | 1. Mở https://e-commerce-dev.hoctest.com/<br>2. Bấm menu **Blog** | URL `/blog/`, HTTP 200; `h1.page-title` = `Blog`; title tab `Blog – E-Commerce (DEV)`; menu Blog được đánh dấu `current-menu-item`; hiển thị 7 bài |
| BLG-L02 | Đúng số lượng và thứ tự bài viết | P1 | Hiển thị | Không đăng nhập | 1. Mở `/blog/`<br>2. Đếm card và ghi lại tiêu đề theo thứ tự | Có đúng 7 `article.post`; thứ tự mới → cũ: 1232, 1231, 1230, 1229, 1228, 1227, 1226; không có bài nháp/riêng tư |
| BLG-L03 | Thành phần trên mỗi card | P1 | UI | Không đăng nhập | 1. Mở `/blog/`<br>2. Kiểm tra card đầu tiên | Card gồm 3 phần: ngày `November 20, 2026` (`time.entry-date`), tiêu đề `h2.entry-title` là link `rel="bookmark"`, đoạn tóm tắt (`.entry-content p`); cả 7 card đều đủ 3 phần; card không hiển thị tác giả, tag, danh mục |
| BLG-L04 | Link tiêu đề đúng permalink | P1 | Điều hướng | Không đăng nhập | 1. Ở `/blog/`, bấm tiêu đề bài 1 | Mở `/bdd-la-gi-viet-test-case-bang-gherkin/` (không có tiền tố `/blog/`); HTTP 200; `h1` trùng tiêu đề bài viết |
| BLG-L05 | Không có phân trang khi số bài ≤ 10 | P2 | Hiển thị | 7 bài hiện tại | 1. Cuộn tới cuối `/blog/`<br>2. Tìm khối phân trang | Không có `.page-numbers` / `navigation.pagination`; toàn bộ 7 bài nằm trên 1 trang |
| BLG-L06 | Trang phân trang không tồn tại | P2 | Điều hướng | 7 bài hiện tại | 1. Mở `/blog/page/2/` | HTTP 404; không hiển thị danh sách bài |
| BLG-L07 | Bố cục lưới 3 cột, không sidebar | P3 | UI | Không đăng nhập | 1. Mở `/blog/` ở desktop ≥ 1200px | `main#primary` có class `no-sidebar`; card xếp 3 cột (`col-lg-4`): 3 + 3 + 1; không có sidebar/widget, không có bộ lọc danh mục |
| BLG-L08 | URL thiếu dấu `/` cuối | P3 | Điều hướng | Không đăng nhập | 1. Mở `https://e-commerce-dev.hoctest.com/blog` | Redirect 301 về `/blog/`; trang hiển thị đúng 7 bài |
| BLG-L09 | Hiển thị trên màn hình nhỏ | P3 | UI | Không đăng nhập | 1. Đặt viewport 375×812<br>2. Mở `/blog/` | Mỗi card chiếm 1 cột; chữ/ảnh không tràn; không có thanh cuộn ngang |
| BLG-L10 | Tải lại trang nhiều lần | P3 | Chức năng | Không đăng nhập | 1. Mở `/blog/`<br>2. F5 3 lần và mở lại ở tab mới | Mỗi lần tải: HTTP 200, vẫn 7 bài, không lỗi 500/trắng trang |

## B. Bài viết chi tiết

| ID | Tiêu đề | P | Loại | Điều kiện trước | Bước | Kết quả mong đợi |
| --- | --- | --- | --- | --- | --- | --- |
| BLG-D01 | Mở bài viết từ danh sách blog | P1 | Chức năng | Đang ở `/blog/` | 1. Bấm tiêu đề bài 1<br>2. Kiểm tra thành phần trang | HTTP 200; `h1.entry-title` = `BDD là gì? Viết test case bằng Gherkin cho dân QA`; có ngày `November 20, 2026`; tác giả `ecom_admin`; nội dung bài; khối tag `Tagged bdd cucumber gherkin playwright`; form bình luận ở cuối bài |
| BLG-D02 | Ngày và tác giả hiển thị đúng | P2 | Hiển thị | Đang ở bài 1232 | 1. Xem khu vực meta<br>2. Kiểm tra link tác giả | Ngày `November 20, 2026` (cả 7 bài cùng ngày); tác giả `ecom_admin` là link tới `/author/ecom_admin/` |
| BLG-D03 | Nội dung rich text hiển thị đúng | P2 | UI | Đang ở bài 1232 | 1. Cuộn hết nội dung bài | Có 5 heading `h2`: `BDD là gì?`, `Cú pháp Gherkin cơ bản`, `Quy tắc Given – When – Then`, `BDD có bắt buộc automation không?`, `Cạm bẫy thường gặp`; có đoạn văn, danh sách, khối code (`pre`/`code`); không lộ ký tự HTML thô (`&lt;`, `&amp;`) |
| BLG-D04 | Khối tag cuối bài và link tag | P2 | Điều hướng | Đang ở bài 1232 | 1. Xem `span.tags-links`<br>2. Bấm tag `bdd` | Có 4 tag: bdd, cucumber, gherkin, playwright; mỗi tag là link `/tag/{slug}/` với `rel="tag"`; bấm `bdd` mở `/tag/bdd/` (HTTP 200) |
| BLG-D05 | Không có sidebar/related/breadcrumb/share | P3 | UI | Đang ở bài 1232 | 1. Kiểm tra toàn trang | Không có sidebar widget, related posts, breadcrumb hay nút share (đúng thiết kế hiện tại) |
| BLG-D06 | Cả 7 bài đều mở được, `h1` khớp tiêu đề | P1 | Chức năng | Có bảng dữ liệu test | 1. Với từng slug trong bảng dữ liệu: mở URL<br>2. So `h1` với tiêu đề trên `/blog/` | 7/7 trả HTTP 200; `h1` trùng tiêu đề; không bài nào 404/500 |
| BLG-D07 | Bài viết không tồn tại | P2 | Điều hướng | Không đăng nhập | 1. Mở `/khong-ton-tai-bai-viet/` | HTTP 404; hiển thị trang 404 của theme; không lộ nội dung bài khác |
| BLG-D08 | Truy cập bằng ID bài viết | P3 | Điều hướng | Không đăng nhập | 1. Mở `/?p=1226` | Redirect 301 về `/istqb-la-gi-lo-trinh-chung-chi-cho-tester/` |
| BLG-D09 | Trang tác giả | P3 | Điều hướng | Không đăng nhập | 1. Mở `/author/ecom_admin/` | HTTP 200; liệt kê đủ 7 bài của `ecom_admin`; bấm tiêu đề mở đúng bài |
| BLG-D10 | Không lỗi console khi xem bài | P3 | UI | Mở DevTools Console | 1. Mở bài 1232<br>2. Cuộn hết trang | Không có lỗi JS nghiêm trọng; không có request 4xx/5xx cho tài nguyên của trang |

## C. Điều hướng, tag, danh mục

| ID | Tiêu đề | P | Loại | Điều kiện trước | Bước | Kết quả mong đợi |
| --- | --- | --- | --- | --- | --- | --- |
| BLG-N01 | Previous trên bài mới nhất | P1 | Điều hướng | Đang ở bài 1232 | 1. Xem `nav.post-navigation`<br>2. Bấm link Previous | Chỉ có `Previous:` (không có Next); nhãn `Cách viết bug report chuẩn mà Developer không thể cãi`; link có `rel="prev"`; bấm mở `/cach-viet-bug-report-chuan/` |
| BLG-N02 | Bài cũ nhất không có Previous | P1 | Điều hướng | Đang ở bài 1226 | 1. Xem `nav.post-navigation` | Chỉ có `Next: 7 kỹ thuật thiết kế test case kinh điển mọi Tester phải biết` (`rel="next"`); không có khối Previous |
| BLG-N03 | Next trên bài cũ nhất | P2 | Điều hướng | Đang ở bài 1226 | 1. Bấm link Next | Mở `/ky-thuat-thiet-ke-test-case-kinh-dien/`; trang mới có Previous trỏ lại bài 1226 |
| BLG-N04 | Đi hết chuỗi Previous rồi Next quay lại | P2 | Điều hướng | Bắt đầu ở bài 1232 | 1. Bấm Previous 6 lần, ghi lại thứ tự<br>2. Bấm Next 6 lần | Chuỗi Previous: 1232 → 1231 → 1230 → 1229 → 1228 → 1227 → 1226, không lặp; chuỗi Next đảo ngược đúng 1226 → 1232 |
| BLG-N05 | Trang tag hợp lệ | P2 | Điều hướng | Không đăng nhập | 1. Mở `/tag/bdd/`<br>2. Mở `/tag/playwright/` | `/tag/bdd/`: HTTP 200, title `bdd – E-Commerce (DEV)`, 1 bài (1232); `/tag/playwright/`: HTTP 200, 2 bài (1232, 1229) |
| BLG-N06 | Tag không tồn tại | P2 | Điều hướng | Không đăng nhập | 1. Mở `/tag/khong-ton-tai-xyz/` | HTTP 404 |
| BLG-N07 | Trang danh mục bài viết | P2 | Điều hướng | Không đăng nhập | 1. Mở lần lượt `/category/kien-thuc-qa/`, `/category/automation/`, `/category/chung-chi/` | HTTP 200 cả 3 trang; số bài: Kiến thức QA 7, Automation 3 (1232, 1229, 1228), Chứng chỉ 1 (1226); chỉ gồm bài thuộc đúng danh mục |
| BLG-N08 | Danh mục không tồn tại | P3 | Điều hướng | Không đăng nhập | 1. Mở `/category/khong-ton-tai/` | HTTP 404 |
| BLG-N09 | RSS feed của blog | P3 | Chức năng | Không đăng nhập | 1. Mở `/feed/`<br>2. Đếm thẻ `<item>` | HTTP 200; XML hợp lệ; 7 `<item>` khớp 7 bài viết; link đúng permalink |

## D. Bình luận

| ID | Tiêu đề | P | Loại | Điều kiện trước | Bước | Kết quả mong đợi |
| --- | --- | --- | --- | --- | --- | --- |
| BLG-C01 | Form bình luận đủ thành phần | P1 | UI | Cuối bài viết 1232 | 1. Cuộn tới `Leave a Reply` | Có textarea `Comment *` (`#comment`, maxlength 65525), `Name *` (`#author`, maxlength 245), `Email *` (`#email`, maxlength 100), `Website` (`#url`, không bắt buộc, maxlength 200), checkbox `Save my name, email, and website in this browser for the next time I comment.`, nút `Post Comment` (`name="submit"`, `id="submit"`); ghi chú `Your email address will not be published. Required fields are marked *`; form action `/wp-comments-post.php`, hidden `comment_post_ID = 1232` |
| BLG-C02 | Gửi khi bỏ trống tất cả | P2 | Validate | Form trống | 1. Bấm `Post Comment` | Trình duyệt chặn submit (ràng buộc `required`), focus vào `Comment`; không có request tới `/wp-comments-post.php`; không tạo bình luận |
| BLG-C03 | Bỏ trống Comment | P2 | Validate | Form trống | 1. Nhập Name, Email hợp lệ<br>2. Bấm `Post Comment` | Trình duyệt chặn submit và báo thiếu `Comment`; không tạo bình luận |
| BLG-C04 | Bỏ trống Name | P2 | Validate | Form trống | 1. Nhập Comment, Email hợp lệ<br>2. Bấm `Post Comment` | Trình duyệt chặn submit và báo thiếu `Name`; không tạo bình luận |
| BLG-C05 | Bỏ trống Email | P2 | Validate | Form trống | 1. Nhập Comment, Name hợp lệ<br>2. Bấm `Post Comment` | Trình duyệt chặn submit và báo thiếu `Email`; không tạo bình luận |
| BLG-C06 | Email sai định dạng | P2 | Validate | Form trống | 1. Nhập Comment, Name hợp lệ<br>2. Email `abc@`<br>3. Bấm `Post Comment` | Trình duyệt chặn (`type="email"`) và báo email không hợp lệ; không tạo bình luận |
| BLG-C07 | Website sai định dạng | P3 | Validate | Form trống | 1. Nhập Comment, Name, Email hợp lệ<br>2. Website `abc`<br>3. Bấm `Post Comment` | Trình duyệt chặn (`type="url"`) và báo URL không hợp lệ; không tạo bình luận |
| BLG-C08 | Gửi bình luận hợp lệ khi chưa đăng nhập | P1 | Chức năng | Form trống | 1. Comment `[QA TEST] Bình luận kiểm thử blog`<br>2. Name `QA Tester`, Email `qa.tester@example.com`<br>3. Bấm `Post Comment`<br>4. Kiểm tra `GET /wp-json/wp/v2/comments?per_page=5` | Không có lỗi; quay lại đúng URL bài viết (không đứng ở `/wp-comments-post.php`); API có bình luận mới đúng nội dung đã gửi (trạng thái chờ duyệt hay đã duyệt: xem mục Chưa xác minh) |
| BLG-C09 | Nội dung chứa thẻ HTML/script | P2 | Bảo mật | Form trống | 1. Comment `[QA TEST] <script>alert('xss')</script>`<br>2. Name, Email hợp lệ<br>3. Bấm `Post Comment` | Không có hộp thoại alert; khi hiển thị, thẻ bị escape thành text (`&lt;script&gt;`) hoặc bị lọc bỏ; không có script thực thi được |
| BLG-C10 | Giới hạn độ dài trường | P2 | Validate | Form trống | 1. Comment dài 65 526 ký tự<br>2. Name 246 ký tự, Email > 100 ký tự, Website > 200 ký tự<br>3. Bấm `Post Comment` | Trình duyệt cắt/chặn theo `maxlength` (65525 / 245 / 100 / 200); không gửi được dữ liệu vượt giới hạn |
| BLG-C11 | Lưu thông tin khi tick checkbox | P2 | Chức năng | Đã gửi thành công 1 bình luận có tick checkbox | 1. Đóng tab, mở lại bài viết<br>2. Xem form bình luận | Name/Email/Website được điền sẵn từ cookie; checkbox vẫn được tick (chưa chạy thực tế — xem mục Chưa xác minh) |
| BLG-C12 | Không tick checkbox | P3 | Chức năng | Đã gửi 1 bình luận không tick checkbox | 1. Mở lại bài viết ở trình duyệt mới (chưa có cookie)<br>2. Xem form | Name/Email/Website để trống; checkbox không được tick |
| BLG-C13 | Gửi trùng nội dung 2 lần | P3 | Chức năng | Đã gửi 1 bình luận | 1. Gửi lại đúng nội dung, Name, Email đó | Ghi nhận kết quả thực tế: hệ thống chặn trùng/đánh dấu spam hoặc tạo 2 bản ghi (chưa có yêu cầu rõ) |
| BLG-C14 | Hiển thị bình luận đã duyệt | P2 | Hiển thị | Có bình luận đã duyệt cho bài 1232 | 1. Mở lại bài 1232<br>2. Xem khu vực `#comments` | Bình luận hiển thị tên, thời gian, nội dung; không hiện email; có link Reply mở form với `comment_parent` tương ứng |
| BLG-C15 | Bình luận chờ duyệt không hiển thị công khai | P2 | Chức năng | Có bình luận đang chờ duyệt | 1. Mở bài viết ở trình duyệt ẩn danh<br>2. Xem `#comments` | Bình luận chưa duyệt không xuất hiện trên giao diện |

## E. Tìm kiếm

| ID | Tiêu đề | P | Loại | Điều kiện trước | Bước | Kết quả mong đợi |
| --- | --- | --- | --- | --- | --- | --- |
| BLG-S01 | Tìm kiếm ở header với từ khoá trong tiêu đề bài viết | P2 | Chức năng | Không đăng nhập | 1. Nhập `BDD` vào ô search ở header<br>2. Enter | Form search có hidden `post_type=product` nên kết quả chỉ gồm sản phẩm; với 1 kết quả, trang tự chuyển 302 tới `/product/playwright-typescript-bdd-tieng-viet/`; bài viết blog không xuất hiện (hành vi hiện tại — cần xác nhận yêu cầu) |
| BLG-S02 | Tìm kiếm toàn site có cả bài viết | P2 | Chức năng | Không đăng nhập | 1. Mở `/?s=BDD` | HTTP 200; `h1.page-title` = `Search Results for: BDD`; kết quả gồm bài viết `BDD là gì? …` và sản phẩm `Playwright TypeScript BDD tiếng Việt`; bài viết hiển thị cùng layout card như `/blog/` |
| BLG-S03 | Tìm kiếm sản phẩm có đúng 1 kết quả | P3 | Chức năng | Không đăng nhập | 1. Mở `/?s=BDD&post_type=product` | Redirect 302 về `/product/playwright-typescript-bdd-tieng-viet/` (WooCommerce tự chuyển khi có 1 kết quả) |
| BLG-S04 | Tìm kiếm không có kết quả | P2 | Chức năng | Không đăng nhập | 1. Mở `/?s=zzzqqqxyz` | HTTP 200; hiển thị `Nothing Found` và `Sorry, but nothing matched your search terms...`; không có card bài viết nào |

## F. REST API

| ID | Tiêu đề | P | Loại | Điều kiện trước | Bước | Kết quả mong đợi |
| --- | --- | --- | --- | --- | --- | --- |
| BLG-A01 | Lấy danh sách bài viết | P2 | API | - | 1. `GET /wp-json/wp/v2/posts?per_page=20&_fields=id,slug,date,title` | HTTP 200; đúng 7 phần tử; id 1232 → 1226; `date` cùng ngày `2026-11-20` |
| BLG-A02 | Lọc theo slug | P3 | API | - | 1. `GET /wp-json/wp/v2/posts?slug=bdd-la-gi-viet-test-case-bang-gherkin&_fields=id,slug,link` | HTTP 200; 1 phần tử; `id = 1232`; `link = https://e-commerce-dev.hoctest.com/bdd-la-gi-viet-test-case-bang-gherkin/` |
| BLG-A03 | ID bài viết không tồn tại | P3 | API | - | 1. `GET /wp-json/wp/v2/posts/999999` | HTTP 404; `code = rest_post_invalid_id`; `message = Invalid post ID.` |
| BLG-A04 | Danh mục bài viết | P3 | API | - | 1. `GET /wp-json/wp/v2/categories?per_page=20&_fields=id,slug,name,count` | HTTP 200; `kien-thuc-qa` count 7, `automation` 3, `chung-chi` 1, `uncategorized` 0 |
| BLG-A05 | Tag bài viết | P3 | API | - | 1. `GET /wp-json/wp/v2/tags?per_page=50&_fields=slug,count` | HTTP 200; 21 tag; `playwright` count 2; các tag còn lại count 1 |
| BLG-A06 | Dữ liệu API khớp giao diện | P2 | API | - | 1. So danh sách bài từ BLG-A01 với 7 card trên `/blog/` | Đủ 7 tiêu đề/slug, thứ tự khớp, không thiếu/thừa ở cả hai phía |
| BLG-A07 | Trạng thái bình luận của bài viết | P3 | API | - | 1. `GET /wp-json/wp/v2/posts?per_page=20&_fields=id,comment_status` | 7/7 bài có `comment_status = open` (form bình luận hiển thị) |
| BLG-A08 | Endpoint bình luận để kiểm chứng | P3 | API | - | 1. `GET /wp-json/wp/v2/comments?per_page=5` | HTTP 200, trả mảng JSON; dùng để xác minh kết quả nhóm BLG-C |

## Chưa xác minh / cần bổ sung

| Nội dung | Ảnh hưởng | Cách xử lý |
| --- | --- | --- |
| Chưa có bình luận nào trên dev → chưa biết gửi xong là hiển thị ngay hay `Your comment is awaiting moderation.` | BLG-C08, C14, C15 | Chạy C08 rồi kiểm tra `GET /wp-json/wp/v2/comments` (trạng thái `approved`/`hold`) |
| Cookie lưu Name/Email/Website sau khi tick checkbox chưa chạy thực tế | BLG-C11, C12 | Chạy trên trình duyệt thật, kiểm tra cookie `comment_author_*` |
| Chống trùng/spam bình luận | BLG-C13 | Hỏi team có yêu cầu hay không (plugin chống spam đang bật/tắt) |
| Chưa có tài khoản admin/customer | Không test được duyệt/xoá bình luận, đăng bài ở admin | Bổ sung tài khoản test vào [../docs/test-data.md](../docs/test-data.md) |
| Responsive `/blog/` (BLG-L09) mới suy ra từ lưới Bootstrap `col-lg-4` | BLG-L09 | Chạy lại trên trình duyệt thật ở 375px và 768px |
| Ô search header có `post_type=product` → không tìm thấy bài blog | BLG-S01 | Xác nhận với team: giữ nguyên hay bỏ giới hạn `post_type` |
| Bài viết nhắc mã giảm giá `HOCTEST_JUN`, `HOCTEST_JAN` | Không thuộc module Blog | Mã không tồn tại trên dev — xem [../docs/test-data.md](../docs/test-data.md) |

## Tài liệu liên quan

- [../docs/blog.md](../docs/blog.md) — đặc tả module Blog
- [../docs/site-overview.md](../docs/site-overview.md) — menu, cấu trúc trang
- [../docs/api-reference.md](../docs/api-reference.md) — endpoint `wp/v2/posts`, `wp/v2/categories`, `wp/v2/tags`
- [../docs/test-data.md](../docs/test-data.md) — dữ liệu mẫu, quy ước giá
- [../docs/catalog-shop.md](../docs/catalog-shop.md) — trang Shop và tìm kiếm sản phẩm (liên quan BLG-S01)
